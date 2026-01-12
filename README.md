
import React, { useState, useMemo, useEffect } from 'react';
import { MONTHLY_TARGETS, OFF_SEASON_RATIOS, PEAK_SEASON_RATIOS } from './constants';
import { MonthlyBudget, AnnualSummary, ExpenseRatios } from './types';
import SummaryCards from './components/SummaryCards';
import Charts from './components/Charts';
import BudgetTable from './components/BudgetTable';
import { getFinancialAdvice } from './services/geminiService';

const App: React.FC = () => {
  const [aiAdvice, setAiAdvice] = useState<string | null>(null);
  const [isLoadingAdvice, setIsLoadingAdvice] = useState(false);

  // 生成月度预算数据
  const monthlyBudgets: MonthlyBudget[] = useMemo(() => {
    return MONTHLY_TARGETS.map(target => {
      const isPeak = target.month >= 11;
      const ratios: ExpenseRatios = isPeak ? PEAK_SEASON_RATIOS : OFF_SEASON_RATIOS;
      
      const revenue = target.monthlyRevenue;
      const ads = revenue * ratios.ads;
      const platform = revenue * ratios.platform;
      const referral = revenue * ratios.referral;
      const cogs = revenue * ratios.cogs;
      const shipping = revenue * ratios.shipping;
      const ops = revenue * ratios.ops;
      const facility = revenue * ratios.facility;
      const labor = revenue * ratios.labor;
      
      const totalExpenses = ads + platform + referral + cogs + shipping + ops + facility + labor;
      const netProfit = revenue - totalExpenses;
      const profitMargin = netProfit / revenue;

      return {
        month: target.month,
        monthName: `${target.month}月`,
        revenue,
        isPeak,
        expenses: {
          ads, platform, referral, cogs, shipping, ops, facility, labor,
          total: totalExpenses
        },
        netProfit,
        profitMargin
      };
    });
  }, []);

  const summary: AnnualSummary = useMemo(() => {
    const totalRevenue = monthlyBudgets.reduce((acc, m) => acc + m.revenue, 0);
    const totalExpenses = monthlyBudgets.reduce((acc, m) => acc + m.expenses.total, 0);
    const totalProfit = totalRevenue - totalExpenses;
    const avgMargin = totalProfit / totalRevenue;

    return { totalRevenue, totalExpenses, totalProfit, avgMargin };
  }, [monthlyBudgets]);

  const handleFetchAdvice = async () => {
    setIsLoadingAdvice(true);
    const advice = await getFinancialAdvice(summary, monthlyBudgets);
    setAiAdvice(advice || "无法加载建议");
    setIsLoadingAdvice(false);
  };

  // 导出 CSV 功能
  const handleExportCSV = () => {
    const headers = ['月份', '营收', '广告费', '平台费', '货款', '运费', '人工', '总支出', '净利润', '利润率'];
    const rows = monthlyBudgets.map(m => [
      m.monthName,
      m.revenue,
      m.expenses.ads.toFixed(2),
      m.expenses.platform.toFixed(2),
      m.expenses.cogs.toFixed(2),
      m.expenses.shipping.toFixed(2),
      m.expenses.labor.toFixed(2),
      m.expenses.total.toFixed(2),
      m.netProfit.toFixed(2),
      (m.profitMargin * 100).toFixed(2) + '%'
    ]);

    const csvContent = "\uFEFF" + [headers, ...rows].map(e => e.join(",")).join("\n");
    const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
    const url = URL.createObjectURL(blob);
    const link = document.createElement("a");
    link.setAttribute("href", url);
    link.setAttribute("download", `Etsy_2026_Budget_Plan.csv`);
    document.body.appendChild(link);
    link.click();
    document.body.removeChild(link);
  };

  return (
    <div className="max-w-7xl mx-auto px-4 py-8 sm:px-6 lg:px-8">
      <header className="mb-10 flex flex-col md:flex-row md:items-end justify-between gap-4">
        <div>
          <div className="flex items-center gap-2 text-orange-600 mb-2">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M12 2v20"/><path d="m17 5-5-3-5 3"/><path d="m17 19-5 3-5-3"/><path d="M2 12h20"/><path d="m5 7 3 5-3 5"/><path d="m19 7-3 5 3 5"/></svg>
            <span className="font-bold tracking-widest uppercase">Etsy Seller Suite</span>
          </div>
          <h1 className="text-3xl font-extrabold text-slate-900 tracking-tight">2026 年度财务预算看板</h1>
          <p className="text-slate-500 mt-2 max-w-2xl">
            基于营收目标与季节性成本比例（淡季参考10月，旺季参考11月）自动生成的全年财务预测报告。
          </p>
        </div>
        <div className="flex gap-3">
          <button 
            onClick={handleExportCSV}
            className="bg-white text-slate-700 border border-slate-200 px-6 py-3 rounded-xl font-semibold flex items-center gap-2 hover:bg-slate-50 transition-all"
          >
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" x2="12" y1="15" y2="3"/></svg>
            导出数据
          </button>
          <button 
            onClick={handleFetchAdvice}
            disabled={isLoadingAdvice}
            className="bg-slate-900 text-white px-6 py-3 rounded-xl font-semibold flex items-center gap-2 hover:bg-slate-800 transition-all disabled:opacity-50"
          >
            {isLoadingAdvice ? (
               <span className="animate-spin h-5 w-5 border-2 border-white/30 border-t-white rounded-full" />
            ) : (
              <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M12 8V4H8"/><rect width="16" height="12" x="4" y="8" rx="2"/><path d="M2 14h2"/><path d="M20 14h2"/><path d="M15 13v2"/><path d="M9 13v2"/></svg>
            )}
            AI 财务分析
          </button>
        </div>
      </header>

      <SummaryCards summary={summary} />

      {aiAdvice && (
        <div className="mb-8 p-6 bg-indigo-50 border border-indigo-100 rounded-2xl relative animate-in fade-in slide-in-from-top-4 duration-500">
          <button onClick={() => setAiAdvice(null)} className="absolute top-4 right-4 text-indigo-400 hover:text-indigo-600">
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M18 6 6 18"/><path d="m6 6 12 12"/></svg>
          </button>
          <div className="flex gap-4">
             <div className="w-10 h-10 bg-indigo-600 rounded-full flex items-center justify-center flex-shrink-0">
               <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="white" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M12 8V4H8"/><rect width="16" height="12" x="4" y="8" rx="2"/><path d="M2 14h2"/><path d="M20 14h2"/><path d="M15 13v2"/><path d="M9 13v2"/></svg>
             </div>
             <div className="text-indigo-900 whitespace-pre-wrap leading-relaxed prose prose-indigo max-w-none">
                <h4 className="font-bold mb-2">AI 智能预算顾问建议：</h4>
                {aiAdvice}
             </div>
          </div>
        </div>
      )}

      <Charts data={monthlyBudgets} />
      
      <BudgetTable data={monthlyBudgets} />

      <footer className="mt-16 pt-8 border-t border-slate-200 text-center text-slate-400 text-sm">
        <p>© 2026 Etsy Seller Dashboard | 根据输入数据生成的财务预测 | 仅供内部参考</p>
      </footer>
    </div>
  );
};

export default App;
# 2026etsy
财务报表
