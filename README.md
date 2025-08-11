Build a web-first app called EMI Buddy using React + Vite + TypeScript + Tailwind and React Router. No server, no Supabase. All state is client-side and persisted to localStorage. Include a simple PWA (installable + offline).
Data (TypeScript types; store JSON in localStorage)
• Loan { id, name, principal:number, annualRate:number, emi?:number, tenureMonths?:number, startMonth:string(YYYY-MM-01) }
• Scenario { id, name:'Snowball'|'Avalanche'|'Custom', monthlyExtra:number, oneTimeExtra:number, oneTimeMonth?:number, customAllocation?:Record<loanId,number> }
• Settings { currency:'INR', rounding:'nearest' }
Seed two demo loans on first launch.
Pages (routes)
• /dashboard – cards per loan (balance left, EMI, payoff month), overall payoff month, months saved & interest saved vs baseline (0 extras).
• /loans – list + buttons.
• /loans/new and /loans/:id – add/edit with live EMI/tenure calculator (if EMI missing, compute from tenure; if tenure missing, estimate by iterating).
• /planner – choose strategy (Snowball/Avalanche/Custom), sliders for monthlyExtra and oneTimeExtra, optionally a month picker for oneTimeMonth. Show KPIs: payoff month, months saved, interest saved. Tiny line chart of remaining balance (Chart.js or lightweight alternative).
• /schedule – month-by-month table (month, loan, scheduledEmi, extra, interest, principalPaid, balance). Group by month with sticky month headers. Buttons: Export CSV and Export JSON.
• /reminders – next due date per loan (startMonth + i months), “Copy WhatsApp message: EMI for {loan} ₹{amount} due on {date}”.
• /settings – toggle language labels (EN/HI basic), JSON Import/Export for all data.
State + storage
• Use Zustand or a small Context + reducer.
• Create a storage.ts helper with get<T>(key, defaults), set<T>(key, value), and versioning (APP_DATA_V1).
• Auto-migrate if keys don’t exist. Debounce writes.
Core math (client-side only)
Create lib/amort.ts with:
• calcEmi(P, annualRate, n) using standard EMI formula (r = annualRate/1200).
• buildPlan({ loans, strategy, monthlyExtra, oneTimeExtra, oneTimeMonth, customAllocation }):
1. Keep each loan’s scheduled EMI fixed, reduce tenure when extra is applied.
2. Apply all extra to focus loan (Snowball = smallest balance, Avalanche = highest rate; Custom = distribute by weights).
3. When a loan closes, roll that EMI into next month’s extra (“snowball effect”).
4. Return { rows, totals, perLoan } where rows[] has monthKey, loanName, scheduledEmi, extraPayment, interest, principalPaid, balance, closedThisMonth. Totals include months, totalInterest, totalPaid, payoffMonthKey.
• Round to nearest rupee. Cap simulation to 600 months safety.
Components
• LoanCard, StrategyPicker, RupeeInput, Slider, KpiChip, ScheduleTable, CsvExportButton, JsonImportExport.
• Format INR with ₹ and en-IN locale.
UX details
• Recompute plan instantly on slider change (no flicker).
• Show baseline vs current (months saved, interest saved) at top of Planner & Dashboard.
• Empty state copy and demo CTA (“Try Avalanche with ₹1,000 extra”).
• Accessible controls (labels, keyboard).
• PWA: manifest + offline cache of built assets.
Acceptance checks
• Two seeded loans → Avalanche with ₹1,000 monthly extra shows earlier payoff than baseline and interest saved ≥ 0.
• One-time extra at month 0 reduces tenure immediately for focus loan.
• CSV export rows match the table.
• Refresh page: data persists from localStorage.
Please scaffold the project now and generate all pages with stubbed UI, then I’ll paste the amort.ts and storage.ts utilities.
⸻
Paste-in utilities (drop these files as-is)
src/lib/amort.ts
export type LoanInput = {
 id: string;
 name: string;
 principal: number;
 annualRate: number;
 emi?: number;
 tenureMonths?: number;
 startMonth?: string; // 'YYYY-MM-01'
};
export type Strategy = 'SNOWBALL' | 'AVALANCHE' | 'CUSTOM';
export type PlanInput = {
 loans: LoanInput[];
 strategy: Strategy;
 monthlyExtra: number;
 oneTimeExtra: number;
 oneTimeMonth?: number;
 customAllocation?: Record<string, number>;
 maxMonths?: number;
 planStartMonth?: string;
};
export type MonthRow = {
 monthIndex: number;
 monthKey: string;
 loanId: string;
 loanName: string;
 scheduledEmi: number;
 extraPayment: number;
 interest: number;
 principalPaid: number;
 balance: number;
 closedThisMonth: boolean;
};
export type PlanResult = {
 rows: MonthRow[];
 totals: { months: number; totalInterest: number; totalPaid: number; payoffMonthKey: string; };
 perLoan: { loanId: string; loanName: string; months: number; interest: number; totalPaid: number; payoffMonthKey: string; }[];
};
const RUPEE = (n: number) => Math.round(n);
export const formatINR = (n: number) => '₹' + RUPEE(n).toLocaleString('en-IN');
export function monthKey(d: Date): string {
 return d.toLocaleString('en-IN', { month: 'short', year: 'numeric' });
}
function parseMonthISO(s?: string): Date { const d = s ? new Date(s) : new Date(); d.setDate(1); d.setHours(0,0,0,0); return d; }
function addMonths(d: Date, m: number): Date { const x = new Date(d.getTime()); x.setMonth(x.getMonth() + m); return x; }
export function calcEmi(P: number, annualRate: number, n: number): number {
 const r = annualRate / 1200;
 if (r === 0) return RUPEE(P / n);
 const pow = Math.pow(1 + r, n);
 return RUPEE(P * r * pow / (pow - 1));
}
type LoanState = { id:string; name:string; r:number; emi:number; balance:number; startOffset:number; closed:boolean; originalEmi:number; };
function payOneMonth(balance: number, r: number, payment: number) {
 const interest = RUPEE(balance * r);
 let principalPaid = payment - interest;
 if (principalPaid < 0) principalPaid = 0;
 if (principalPaid > balance) principalPaid = balance;
 const newBalance = RUPEE(balance - principalPaid);
 return { interest: RUPEE(interest), principalPaid: RUPEE(principalPaid), newBalance };
}
function normalize(loans: LoanInput[], planStart: Date): LoanState[] {
 return loans.map(L => {
   const r = L.annualRate / 1200;
   const start = parseMonthISO(L.startMonth);
   let startOffset = 0;
   if (start.getTime() > planStart.getTime()) {
     startOffset = (start.getFullYear() - planStart.getFullYear()) * 12 + (start.getMonth() - planStart.getMonth());
   }
   let emi = 0;
   if (L.emi && L.emi > 0) {
     emi = RUPEE(L.emi);
     if (emi <= Math.ceil(L.principal * r)) emi = Math.ceil(L.principal * r) + 10;
   } else if (L.tenureMonths && L.tenureMonths > 0) {
     emi = calcEmi(L.principal, L.annualRate, L.tenureMonths);
   } else {
     emi = calcEmi(L.principal, L.annualRate, 36);
   }
   return { id:L.id, name:L.name, r, emi, balance: RUPEE(L.principal), startOffset, closed:false, originalEmi: emi };
 });
}
function orderLoans(loans: LoanState[], strategy: Strategy): LoanState[] {
 const open = loans.filter(l => !l.closed);
 if (strategy === 'SNOWBALL') open.sort((a,b)=> a.balance - b.balance || a.r - b.r);
 else if (strategy === 'AVALANCHE') open.sort((a,b)=> b.r - a.r || a.balance - b.balance);
 const closed = loans.filter(l => l.closed);
 return [...open, ...closed];
}
export function buildPlan(input: PlanInput): PlanResult {
 const planStart = parseMonthISO(input.planStartMonth);
 const maxMonths = input.maxMonths ?? 600;
 const oneTimeMonth = input.oneTimeMonth ?? 0;
 const customW = input.customAllocation ?? {};
 const loans = normalize(input.loans, planStart);
 const rows: MonthRow[] = [];
 let month = 0;
 let freedEmi = 0;
 const payoffMap: Record<string,string> = {};
 while (month < maxMonths && loans.some(l=>!l.closed)) {
   const now = addMonths(planStart, month);
   const mKey = monthKey(now);
   const ordered = orderLoans(loans, input.strategy);
   let extraBudget = RUPEE(input.monthlyExtra + freedEmi);
   if (month === oneTimeMonth) extraBudget += RUPEE(input.oneTimeExtra);
   const monthRows: MonthRow[] = [];
   // Scheduled EMIs
   for (const l of ordered) {
     if (l.closed) continue;
     if (month < l.startOffset) {
       monthRows.push({ monthIndex:month, monthKey:mKey, loanId:l.id, loanName:l.name, scheduledEmi:0, extraPayment:0, interest:0, principalPaid:0, balance:l.balance, closedThisMonth:false });
       continue;
     }
     const {interest, principalPaid, newBalance} = payOneMonth(l.balance, l.r, l.emi);
     monthRows.push({ monthIndex:month, monthKey:mKey, loanId:l.id, loanName:l.name, scheduledEmi:l.emi, extraPayment:0, interest, principalPaid, balance:newBalance, closedThisMonth:newBalance<=0 });
     l.balance = newBalance;
   }
   // Apply extra
   if (extraBudget > 0) {
     if (input.strategy === 'CUSTOM') {
       const targets = loans.filter(l => !l.closed && month >= l.startOffset);
       const weightSum = targets.reduce((s,t)=> s + (customW[t.id] ?? 0), 0) || 1;
       for (const t of targets) {
         if (extraBudget <= 0) break;
         const share = Math.floor(extraBudget * ((customW[t.id] ?? 0) / weightSum));
         if (share <= 0) continue;
         const row = monthRows.find(r => r.loanId === t.id)!;
         const { principalPaid, newBalance } = payOneMonth(t.balance, t.r, share);
         row.extraPayment += share;
         row.principalPaid += principalPaid;
         row.balance = newBalance;
         row.closedThisMonth = row.closedThisMonth || (newBalance <= 0);
         t.balance = newBalance;
         extraBudget -= share;
       }
       if (extraBudget > 0) {
         const t = loans.find(l => !l.closed && month >= l.startOffset);
         if (t) {
           const row = monthRows.find(r => r.loanId === t.id)!;
           const { principalPaid, newBalance } = payOneMonth(t.balance, t.r, extraBudget);
           row.extraPayment += extraBudget;
           row.principalPaid += principalPaid;
           row.balance = newBalance;
           row.closedThisMonth = row.closedThisMonth || (newBalance <= 0);
           t.balance = newBalance;
           extraBudget = 0;
         }
       }
     } else {
       const focus = ordered.find(l => !l.closed && month >= l.startOffset);
       if (focus) {
         const row = monthRows.find(r => r.loanId === focus.id)!;
         const { principalPaid, newBalance } = payOneMonth(focus.balance, focus.r, extraBudget);
         row.extraPayment += extraBudget;
         row.principalPaid += principalPaid;
         row.balance = newBalance;
         row.closedThisMonth = row.closedThisMonth || (newBalance <= 0);
         focus.balance = newBalance;
         extraBudget = 0;
       }
     }
   }
   // Close + free EMIs
   let newlyFreed = 0;
   for (const l of loans) {
     const row = monthRows.find(r => r.loanId === l.id)!;
     if (!l.closed && row.balance <= 0 && month >= l.startOffset) {
       l.closed = true; newlyFreed += l.emi; payoffMap[l.id] = mKey;
     }
   }
   if (newlyFreed > 0) freedEmi += newlyFreed;
   rows.push(...monthRows);
   month++;
 }
 const perLoanMap: Record<string, {name:string; interest:number; total:number; months:number}> = {};
 for (const r of rows) {
   if (!perLoanMap[r.loanId]) perLoanMap[r.loanId] = { name:r.loanName, interest:0, total:0, months:0 };
   perLoanMap[r.loanId].interest += r.interest;
   perLoanMap[r.loanId].total += r.scheduledEmi + r.extraPayment;
   if (r.scheduledEmi > 0 || r.extraPayment > 0) perLoanMap[r.loanId].months++;
 }
 const perLoan = Object.entries(perLoanMap).map(([loanId, v]) => ({
   loanId, loanName:v.name,
   months:v.months,
   interest: RUPEE(v.interest),
   totalPaid: RUPEE(v.total),
   payoffMonthKey: payoffMap[loanId] ?? '—',
 }));
 const activeRows = rows.filter(r => r.scheduledEmi > 0 || r.extraPayment > 0);
 const lastActive = activeRows.length ? activeRows.reduce((m, r) => Math.max(m, r.monthIndex), 0) : 0;
 const payoffMonthKey = monthKey(addMonths(planStart, lastActive));
 const totalInterest = RUPEE(rows.reduce((s, r) => s + r.interest, 0));
 const totalPaid = RUPEE(rows.reduce((s, r) => s + r.scheduledEmi + r.extraPayment, 0));
 return { rows, totals: { months:lastActive+1, totalInterest, totalPaid, payoffMonthKey }, perLoan };
}
src/lib/storage.ts
const NS = 'EMI_BUDDY_V1';
export function get<T>(key: string, defaults: T): T {
 try {
   const raw = localStorage.getItem(`${NS}:${key}`);
   return raw ? JSON.parse(raw) as T : defaults;
 } catch { return defaults; }
}
export function set<T>(key: string, value: T) {
 try { localStorage.setItem(`${NS}:${key}`, JSON.stringify(value)); } catch {}
}
export function wipeAll() {
 Object.keys(localStorage).forEach(k => { if (k.startsWith(NS+':')) localStorage.removeItem(k); });
}
Seed data to run once (e.g., in App.tsx on first load)
import { get, set } from './lib/storage';
const seeded = get<boolean>('seeded', false);
if (!seeded) {
 const loans = [
   { id:'loan-bike', name:'Bike Loan', principal:80000, annualRate:13.5, emi:2700, startMonth:new Date().toISOString().slice(0,7)+'-01' },
   { id:'loan-phone', name:'Phone Loan', principal:40000, annualRate:18.0, emi:2000, startMonth:new Date().toISOString().slice(0,7)+'-01' },
 ];
 set('loans', loans); set('seeded', true);
}
CSV export helper
export function rowsToCsv(rows: any[]): string {
 if (!rows.length) return '';
 const headers = Object.keys(rows[0]);
 const esc = (v:any)=> `"${String(v).replace(/"/g,'""')}"`;
 const lines = [headers.join(',')].concat(rows.map(r => headers.map(h => esc((r as any)[h] ?? '')).join(',')));
 return lines.join('\n');
}

⸻
What to type next if Lovable asks again
• “Proceed with React + Vite + TypeScript + Tailwind, React Router, localStorage only. Generate all pages and wire stubs to amort.ts. Add PWA manifest and offline caching.”
