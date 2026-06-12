import React, { useEffect, useMemo, useState } from 'react';
import { createRoot } from 'react-dom/client';
import {
  BarChart3,
  Download,
  FileSpreadsheet,
  LayoutDashboard,
  LogOut,
  Menu,
  Moon,
  Pencil,
  Plus,
  Printer,
  ReceiptText,
  Search,
  Sun,
  Trash2,
  X
} from 'lucide-react';
import './styles.css';

const LOGO_URL = '/cee-max-logo.png';
const STORAGE_KEY = 'ceeMaxReactOnlyData';
const SESSION_KEY = 'ceeMaxReactOnlySession';

const defaultUsers = [
  { id: 1, name: 'System Admin', email: 'admin@cee-max.local', password: 'Admin12345!', role: 'admin' },
  { id: 2, name: 'Sales Staff', email: 'sales@cee-max.local', password: 'Sales12345!', role: 'sales' }
];

const emptyForm = {
  customer_name: '',
  customer_phone: '',
  customer_address: '',
  product_description: '',
  quantity: 1,
  unit_price: 0,
  amount_paid: 0,
  payment_method: 'Cash',
  sales_representative: '',
  customer_signature: '',
  authorized_signature: '',
  notes: ''
};

function loadData() {
  const stored = localStorage.getItem(STORAGE_KEY);
  if (stored) return JSON.parse(stored);
  const fresh = { users: defaultUsers, receipts: [], nextNumber: 1 };
  localStorage.setItem(STORAGE_KEY, JSON.stringify(fresh));
  return fresh;
}

function saveData(data) {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
}

function formatCurrency(value) {
  return new Intl.NumberFormat('en-NG', { style: 'currency', currency: 'NGN' }).format(Number(value || 0));
}

function formatDate(value) {
  return value ? new Date(value).toLocaleDateString('en-GB') : '';
}

function formatDateTime(value) {
  return value ? new Date(value).toLocaleString('en-GB') : '';
}

function receiptNumber(value) {
  return String(value).padStart(4, '0');
}

function escapeHtml(value) {
  return String(value ?? '')
    .replaceAll('&', '&amp;')
    .replaceAll('<', '&lt;')
    .replaceAll('>', '&gt;')
    .replaceAll('"', '&quot;')
    .replaceAll("'", '&#039;');
}

function App() {
  const [data, setData] = useState(loadData);
  const [user, setUser] = useState(JSON.parse(localStorage.getItem(SESSION_KEY) || 'null'));
  const [route, setRoute] = useState('dashboard');
  const [dark, setDark] = useState(localStorage.getItem('ceeMaxTheme') === 'dark');

  useEffect(() => {
    document.documentElement.classList.toggle('dark', dark);
    localStorage.setItem('ceeMaxTheme', dark ? 'dark' : 'light');
  }, [dark]);

  function updateData(next) {
    const resolved = typeof next === 'function' ? next(data) : next;
    saveData(resolved);
    setData(resolved);
  }

  function login(email, password) {
    const found = data.users.find((item) => item.email.toLowerCase() === email.toLowerCase() && item.password === password);
    if (!found) return false;
    const session = { id: found.id, name: found.name, email: found.email, role: found.role };
    localStorage.setItem(SESSION_KEY, JSON.stringify(session));
    setUser(session);
    return true;
  }

  function logout() {
    localStorage.removeItem(SESSION_KEY);
    setUser(null);
  }

  if (!user) {
    return <Login login={login} dark={dark} setDark={setDark} />;
  }

  return <Shell data={data} updateData={updateData} user={user} route={route} setRoute={setRoute} dark={dark} setDark={setDark} logout={logout} />;
}

function Login({ login, dark, setDark }) {
  const [email, setEmail] = useState('admin@cee-max.local');
  const [password, setPassword] = useState('Admin12345!');
  const [error, setError] = useState('');

  function submit(event) {
    event.preventDefault();
    if (!login(email, password)) setError('Invalid email or password');
  }

  return (
    <main className="min-h-screen bg-stone-100 text-ink dark:bg-zinc-950 dark:text-zinc-100">
      <div className="mx-auto grid min-h-screen max-w-6xl items-center gap-8 px-4 py-8 lg:grid-cols-[1fr_420px]">
        <section>
          <img className="mb-6 h-24 w-24 rounded bg-black object-contain p-2" src={LOGO_URL} alt="Cee-max logo" />
          <h1 className="max-w-2xl text-4xl font-bold tracking-normal sm:text-5xl">Cee-max Digital Receipt Management System</h1>
          <p className="mt-4 max-w-xl text-base text-zinc-600 dark:text-zinc-300">
            A Netlify-ready React app for receipts, reports, printing, and exports.
          </p>
        </section>
        <form onSubmit={submit} className="card">
          <div className="mb-6 flex items-center justify-between">
            <h2 className="text-xl font-semibold">Staff Login</h2>
            <button type="button" className="icon-button" onClick={() => setDark(!dark)} aria-label="Toggle theme">
              {dark ? <Sun size={18} /> : <Moon size={18} />}
            </button>
          </div>
          <label className="field">
            <span>Email</span>
            <input value={email} onChange={(event) => setEmail(event.target.value)} type="email" required />
          </label>
          <label className="field mt-4">
            <span>Password</span>
            <input value={password} onChange={(event) => setPassword(event.target.value)} type="password" required />
          </label>
          <button className="primary-button mt-6 w-full" type="submit">Login</button>
          {error && <p className="toast mt-4">{error}</p>}
        </form>
      </div>
    </main>
  );
}

function Shell({ data, updateData, user, route, setRoute, dark, setDark, logout }) {
  const [open, setOpen] = useState(false);
  const nav = [
    ['dashboard', LayoutDashboard, 'Dashboard'],
    ['new', Plus, 'New Receipt'],
    ['receipts', ReceiptText, 'Receipts'],
    ['reports', BarChart3, 'Reports']
  ];

  return (
    <div className="min-h-screen bg-stone-100 text-ink dark:bg-zinc-950 dark:text-zinc-100">
      <aside className={`fixed inset-y-0 left-0 z-30 w-72 border-r border-zinc-200 bg-white p-4 transition dark:border-zinc-800 dark:bg-zinc-900 ${open ? 'translate-x-0' : '-translate-x-full'} lg:translate-x-0`}>
        <div className="mb-8 flex items-center justify-between">
          <div className="flex items-center gap-3">
            <img className="h-11 w-11 rounded bg-black object-contain p-1" src={LOGO_URL} alt="Cee-max logo" />
            <div>
              <p className="font-semibold">Cee-max</p>
              <p className="text-xs text-zinc-500">Manufacturing Ltd</p>
            </div>
          </div>
          <button className="icon-button lg:hidden" onClick={() => setOpen(false)} aria-label="Close menu"><X size={18} /></button>
        </div>
        <nav className="space-y-2">
          {nav.map(([id, Icon, label]) => (
            <button key={id} className={`nav-button ${route === id ? 'active' : ''}`} onClick={() => { setRoute(id); setOpen(false); }}>
              <Icon size={18} /> {label}
            </button>
          ))}
        </nav>
      </aside>
      <div className="lg:pl-72">
        <header className="sticky top-0 z-20 flex min-h-16 items-center justify-between border-b border-zinc-200 bg-white/90 px-4 backdrop-blur dark:border-zinc-800 dark:bg-zinc-900/90">
          <div className="flex items-center gap-3">
            <button className="icon-button lg:hidden" onClick={() => setOpen(true)} aria-label="Open menu"><Menu size={18} /></button>
            <div>
              <p className="font-semibold">{user.name}</p>
              <p className="text-xs capitalize text-zinc-500">{user.role}</p>
            </div>
          </div>
          <div className="flex items-center gap-2">
            <button className="icon-button" onClick={() => setDark(!dark)} aria-label="Toggle theme">{dark ? <Sun size={18} /> : <Moon size={18} />}</button>
            <button className="icon-button" onClick={logout} aria-label="Log out"><LogOut size={18} /></button>
          </div>
        </header>
        <main className="p-4 sm:p-6">
          {route === 'dashboard' && <Home receipts={data.receipts} setRoute={setRoute} />}
          {route === 'new' && <ReceiptForm data={data} updateData={updateData} user={user} onSaved={() => setRoute('receipts')} />}
          {route === 'receipts' && <Receipts data={data} updateData={updateData} user={user} />}
          {route === 'reports' && <Reports receipts={data.receipts} />}
        </main>
      </div>
    </div>
  );
}

function Home({ receipts, setRoute }) {
  const today = receipts.filter((item) => formatDate(item.transaction_at) === formatDate(new Date()));
  return (
    <div className="space-y-6">
      <div className="flex flex-col justify-between gap-3 sm:flex-row sm:items-center">
        <div>
          <h1 className="text-2xl font-bold">Dashboard</h1>
          <p className="text-sm text-zinc-500">Today at a glance</p>
        </div>
        <button className="primary-button" onClick={() => setRoute('new')}><Plus size={18} /> Create Receipt</button>
      </div>
      <Stats receipts={today} />
    </div>
  );
}

function Stats({ receipts }) {
  const totals = useMemo(() => ({
    receipts: receipts.length,
    revenue: receipts.reduce((sum, item) => sum + Number(item.total_amount || 0), 0),
    paid: receipts.reduce((sum, item) => sum + Number(item.amount_paid || 0), 0),
    outstanding: receipts.reduce((sum, item) => sum + Number(item.balance || 0), 0)
  }), [receipts]);

  return (
    <div className="grid gap-4 md:grid-cols-4">
      <Stat label="Receipts" value={totals.receipts} />
      <Stat label="Revenue" value={formatCurrency(totals.revenue)} />
      <Stat label="Paid" value={formatCurrency(totals.paid)} />
      <Stat label="Outstanding" value={formatCurrency(totals.outstanding)} />
    </div>
  );
}

function Stat({ label, value }) {
  return (
    <section className="card">
      <p className="text-sm text-zinc-500">{label}</p>
      <p className="mt-2 text-2xl font-bold">{value}</p>
    </section>
  );
}

function ReceiptForm({ data, updateData, edit, user, onSaved, onCancel }) {
  const [form, setForm] = useState(edit || { ...emptyForm, sales_representative: user.name });
  const [status, setStatus] = useState('');
  const total = Number(form.quantity || 0) * Number(form.unit_price || 0);
  const balance = total - Number(form.amount_paid || 0);

  function update(field, value) {
    setForm((current) => ({ ...current, [field]: value }));
  }

  function submit(event) {
    event.preventDefault();
    const normalized = {
      ...form,
      quantity: Number(form.quantity),
      unit_price: Number(form.unit_price),
      total_amount: Number(total.toFixed(2)),
      amount_paid: Number(form.amount_paid),
      balance: Number(balance.toFixed(2))
    };

    if (edit) {
      updateData((current) => ({
        ...current,
        receipts: current.receipts.map((item) => item.id === edit.id ? { ...item, ...normalized, updated_at: new Date().toISOString() } : item)
      }));
    } else {
      updateData((current) => ({
        ...current,
        nextNumber: current.nextNumber + 1,
        receipts: [
          {
            ...normalized,
            id: crypto.randomUUID(),
            receipt_number: receiptNumber(current.nextNumber),
            transaction_at: new Date().toISOString(),
            created_by: user.id,
            created_at: new Date().toISOString()
          },
          ...current.receipts
        ]
      }));
    }

    setStatus('Receipt saved successfully');
    setForm({ ...emptyForm, sales_representative: user.name });
    onSaved?.();
  }

  return (
    <form onSubmit={submit} className="space-y-6">
      <div className="flex flex-col justify-between gap-3 sm:flex-row sm:items-center">
        <div>
          <h1 className="text-2xl font-bold">{edit ? `Edit Receipt ${edit.receipt_number}` : 'Create New Receipt'}</h1>
          <p className="text-sm text-zinc-500">Receipt number and date are automatic.</p>
        </div>
        <div className="flex gap-2">
          {onCancel && <button type="button" className="secondary-button" onClick={onCancel}>Cancel</button>}
          <button className="primary-button" type="submit"><ReceiptText size={18} /> Save Receipt</button>
        </div>
      </div>
      <section className="card grid gap-4 md:grid-cols-2">
        <Input label="Customer Name" value={form.customer_name} onChange={(v) => update('customer_name', v)} required />
        <Input label="Customer Phone Number" value={form.customer_phone} onChange={(v) => update('customer_phone', v)} required />
        <Input label="Customer Address" value={form.customer_address || ''} onChange={(v) => update('customer_address', v)} className="md:col-span-2" />
        <Textarea label="Product Description" value={form.product_description} onChange={(v) => update('product_description', v)} required className="md:col-span-2" />
        <Input label="Quantity" type="number" value={form.quantity} onChange={(v) => update('quantity', v)} required />
        <Input label="Unit Price" type="number" value={form.unit_price} onChange={(v) => update('unit_price', v)} required />
        <Input label="Amount Paid" type="number" value={form.amount_paid} onChange={(v) => update('amount_paid', v)} required />
        <label className="field">
          <span>Payment Method</span>
          <select value={form.payment_method} onChange={(event) => update('payment_method', event.target.value)}>
            {['Cash', 'Bank Transfer', 'POS', 'Cheque', 'Credit'].map((method) => <option key={method}>{method}</option>)}
          </select>
        </label>
        <Input label="Sales Representative" value={form.sales_representative} onChange={(v) => update('sales_representative', v)} required />
        <Input label="Customer Signature" value={form.customer_signature || ''} onChange={(v) => update('customer_signature', v)} />
        <Input label="Authorized Signature" value={form.authorized_signature || ''} onChange={(v) => update('authorized_signature', v)} />
        <Textarea label="Notes/Remarks" value={form.notes || ''} onChange={(v) => update('notes', v)} className="md:col-span-2" />
        <div className="grid gap-3 md:col-span-2 sm:grid-cols-3">
          <Stat label="Total Amount" value={formatCurrency(total)} />
          <Stat label="Amount Paid" value={formatCurrency(form.amount_paid)} />
          <Stat label="Balance" value={formatCurrency(balance)} />
        </div>
      </section>
      {status && <p className="toast">{status}</p>}
    </form>
  );
}

function Input({ label, value, onChange, type = 'text', required, className = '' }) {
  return (
    <label className={`field ${className}`}>
      <span>{label}</span>
      <input type={type} value={value} onChange={(event) => onChange(event.target.value)} required={required} step={type === 'number' ? '0.01' : undefined} />
    </label>
  );
}

function Textarea({ label, value, onChange, required, className = '' }) {
  return (
    <label className={`field ${className}`}>
      <span>{label}</span>
      <textarea rows="3" value={value} onChange={(event) => onChange(event.target.value)} required={required} />
    </label>
  );
}

function Receipts({ data, updateData, user }) {
  const [filters, setFilters] = useState({ search: '', from: '', to: '' });
  const [editing, setEditing] = useState(null);
  const receipts = useMemo(() => data.receipts.filter((receipt) => {
    const text = `${receipt.receipt_number} ${receipt.customer_name} ${receipt.customer_phone} ${receipt.product_description}`.toLowerCase();
    const matchesSearch = !filters.search || text.includes(filters.search.toLowerCase());
    const date = receipt.transaction_at.slice(0, 10);
    const afterFrom = !filters.from || date >= filters.from;
    const beforeTo = !filters.to || date <= filters.to;
    return matchesSearch && afterFrom && beforeTo;
  }), [data.receipts, filters]);

  function remove(id) {
    if (!confirm('Delete this receipt?')) return;
    updateData((current) => ({ ...current, receipts: current.receipts.filter((item) => item.id !== id) }));
  }

  function exportCsv() {
    const headers = ['Receipt Number', 'Date', 'Customer', 'Phone', 'Product', 'Quantity', 'Unit Price', 'Total', 'Paid', 'Balance', 'Payment'];
    const rows = receipts.map((r) => [r.receipt_number, formatDate(r.transaction_at), r.customer_name, r.customer_phone, r.product_description, r.quantity, r.unit_price, r.total_amount, r.amount_paid, r.balance, r.payment_method]);
    downloadText('cee-max-receipts.csv', [headers, ...rows].map((row) => row.map((cell) => `"${String(cell ?? '').replaceAll('"', '""')}"`).join(',')).join('\n'), 'text/csv');
  }

  function exportExcel() {
    const rows = receipts.map((r) => `
      <tr>
        <td>${escapeHtml(r.receipt_number)}</td><td>${escapeHtml(formatDate(r.transaction_at))}</td><td>${escapeHtml(r.customer_name)}</td>
        <td>${escapeHtml(r.customer_phone)}</td><td>${escapeHtml(r.product_description)}</td><td>${escapeHtml(r.quantity)}</td>
        <td>${escapeHtml(r.unit_price)}</td><td>${escapeHtml(r.total_amount)}</td><td>${escapeHtml(r.amount_paid)}</td><td>${escapeHtml(r.balance)}</td><td>${escapeHtml(r.payment_method)}</td>
      </tr>
    `).join('');
    downloadText('cee-max-receipts.xls', `<table><tbody>${rows}</tbody></table>`, 'application/vnd.ms-excel');
  }

  if (editing) {
    return <ReceiptForm data={data} updateData={updateData} edit={editing} user={user} onSaved={() => setEditing(null)} onCancel={() => setEditing(null)} />;
  }

  return (
    <div className="space-y-5">
      <div className="flex flex-col justify-between gap-3 xl:flex-row xl:items-center">
        <div>
          <h1 className="text-2xl font-bold">Receipts</h1>
          <p className="text-sm text-zinc-500">Search, edit, print, delete, and export receipt records.</p>
        </div>
        <div className="flex flex-wrap gap-2">
          <button className="secondary-button" onClick={exportCsv}><Download size={18} /> Export CSV</button>
          <button className="secondary-button" onClick={exportExcel}><FileSpreadsheet size={18} /> Export Excel</button>
        </div>
      </div>
      <section className="card grid gap-3 md:grid-cols-[1fr_160px_160px]">
        <label className="field">
          <span>Search Receipts</span>
          <div className="relative">
            <Search className="pointer-events-none absolute left-3 top-3 text-zinc-400" size={18} />
            <input className="pl-10" value={filters.search} onChange={(event) => setFilters({ ...filters, search: event.target.value })} />
          </div>
        </label>
        <Input label="From" type="date" value={filters.from} onChange={(v) => setFilters({ ...filters, from: v })} />
        <Input label="To" type="date" value={filters.to} onChange={(v) => setFilters({ ...filters, to: v })} />
      </section>
      <section className="overflow-hidden rounded-lg border border-zinc-200 bg-white dark:border-zinc-800 dark:bg-zinc-900">
        <div className="overflow-x-auto">
          <table className="min-w-[980px] w-full text-left text-sm">
            <thead className="bg-zinc-50 text-xs uppercase text-zinc-500 dark:bg-zinc-800">
              <tr>
                {['No', 'Date', 'Customer', 'Product', 'Total', 'Paid', 'Balance', 'Actions'].map((head) => <th key={head} className="px-4 py-3">{head}</th>)}
              </tr>
            </thead>
            <tbody>
              {receipts.map((receipt) => (
                <tr key={receipt.id} className="border-t border-zinc-100 dark:border-zinc-800">
                  <td className="px-4 py-3 font-semibold">{receipt.receipt_number}</td>
                  <td className="px-4 py-3">{formatDate(receipt.transaction_at)}</td>
                  <td className="px-4 py-3">{receipt.customer_name}<br /><span className="text-xs text-zinc-500">{receipt.customer_phone}</span></td>
                  <td className="px-4 py-3">{receipt.product_description}</td>
                  <td className="px-4 py-3">{formatCurrency(receipt.total_amount)}</td>
                  <td className="px-4 py-3">{formatCurrency(receipt.amount_paid)}</td>
                  <td className="px-4 py-3">{formatCurrency(receipt.balance)}</td>
                  <td className="px-4 py-3">
                    <div className="flex gap-2">
                      <button className="icon-button" onClick={() => printReceipt(receipt)} aria-label="Print receipt"><Printer size={16} /></button>
                      <button className="icon-button" onClick={() => setEditing(receipt)} aria-label="Edit receipt"><Pencil size={16} /></button>
                      {user.role === 'admin' && <button className="icon-button danger" onClick={() => remove(receipt.id)} aria-label="Delete receipt"><Trash2 size={16} /></button>}
                    </div>
                  </td>
                </tr>
              ))}
            </tbody>
          </table>
        </div>
      </section>
    </div>
  );
}

function Reports({ receipts }) {
  const [period, setPeriod] = useState('daily');
  const filtered = useMemo(() => {
    const now = new Date();
    return receipts.filter((item) => {
      const date = new Date(item.transaction_at);
      if (period === 'daily') return formatDate(date) === formatDate(now);
      if (period === 'weekly') {
        const diff = (now - date) / (1000 * 60 * 60 * 24);
        return diff >= 0 && diff <= 7;
      }
      return date.getMonth() === now.getMonth() && date.getFullYear() === now.getFullYear();
    });
  }, [receipts, period]);

  return (
    <div className="space-y-5">
      <div className="flex flex-col justify-between gap-3 sm:flex-row sm:items-center">
        <div>
          <h1 className="text-2xl font-bold">Reports</h1>
          <p className="text-sm text-zinc-500">Daily, weekly, monthly, and outstanding balance reports.</p>
        </div>
        <div className="inline-flex rounded border border-zinc-200 bg-white p-1 dark:border-zinc-800 dark:bg-zinc-900">
          {['daily', 'weekly', 'monthly'].map((item) => (
            <button key={item} className={`rounded px-3 py-2 text-sm font-semibold capitalize ${period === item ? 'bg-brand-700 text-white' : 'text-zinc-500'}`} onClick={() => setPeriod(item)}>
              {item}
            </button>
          ))}
        </div>
      </div>
      <Stats receipts={filtered} />
      <section className="card">
        <h2 className="mb-3 font-semibold">Outstanding Balances</h2>
        <div className="grid gap-3 md:grid-cols-2 xl:grid-cols-3">
          {receipts.filter((item) => Number(item.balance) > 0).map((item) => (
            <article key={item.id} className="rounded border border-zinc-200 p-3 dark:border-zinc-800">
              <p className="font-semibold">{item.customer_name}</p>
              <p className="text-sm text-zinc-500">{item.receipt_number} · {formatDateTime(item.transaction_at)}</p>
              <p className="mt-2 text-lg font-bold text-brand-700 dark:text-brand-100">{formatCurrency(item.balance)}</p>
            </article>
          ))}
        </div>
      </section>
    </div>
  );
}

function downloadText(filename, content, type) {
  const url = URL.createObjectURL(new Blob([content], { type }));
  const link = document.createElement('a');
  link.href = url;
  link.download = filename;
  link.click();
  URL.revokeObjectURL(url);
}

function printReceipt(receipt) {
  const win = window.open('', '_blank', 'width=900,height=1100');
  if (!win) return;
  const logoUrl = `${window.location.origin}${LOGO_URL}`;
  win.document.write(`
    <html>
      <head>
        <title>Cee-max Receipt ${escapeHtml(receipt.receipt_number)}</title>
        <style>
          body { font-family: Arial, sans-serif; color: #16211f; margin: 32px; }
          .header { text-align: center; border-bottom: 3px solid #0f6d58; padding-bottom: 16px; }
          .logo { width: 82px; height: 82px; margin: 0 auto 8px; background: #000; object-fit: contain; border-radius: 4px; padding: 6px; }
          h1 { margin: 0; color: #0f6d58; }
          .meta { display: flex; justify-content: space-between; margin: 24px 0; font-weight: 700; }
          table { width: 100%; border-collapse: collapse; }
          td { border: 1px solid #d4d4d8; padding: 10px; vertical-align: top; }
          td:first-child { width: 32%; font-weight: 700; background: #f4f4f5; }
          .signatures { display: flex; justify-content: space-between; margin-top: 80px; }
          .line { border-top: 1px solid #16211f; width: 220px; text-align: center; padding-top: 8px; }
        </style>
      </head>
      <body>
        <section class="header">
          <img class="logo" src="${logoUrl}" alt="Cee-max logo" />
          <h1>Cee-max Manufacturing Ltd</h1>
          <p>ceemaxmanufacturingltd@gmail.com | 07026672259, 08147638115 | https://cee-max.ver</p>
        </section>
        <section class="meta"><span>Receipt No: ${escapeHtml(receipt.receipt_number)}</span><span>Date: ${escapeHtml(formatDate(receipt.transaction_at))}</span></section>
        <table>
          <tr><td>Customer Name</td><td>${escapeHtml(receipt.customer_name)}</td></tr>
          <tr><td>Customer Phone Number</td><td>${escapeHtml(receipt.customer_phone)}</td></tr>
          <tr><td>Customer Address</td><td>${escapeHtml(receipt.customer_address || '')}</td></tr>
          <tr><td>Product Description</td><td>${escapeHtml(receipt.product_description)}</td></tr>
          <tr><td>Quantity</td><td>${escapeHtml(receipt.quantity)}</td></tr>
          <tr><td>Unit Price</td><td>${escapeHtml(formatCurrency(receipt.unit_price))}</td></tr>
          <tr><td>Total Amount</td><td>${escapeHtml(formatCurrency(receipt.total_amount))}</td></tr>
          <tr><td>Amount Paid</td><td>${escapeHtml(formatCurrency(receipt.amount_paid))}</td></tr>
          <tr><td>Balance</td><td>${escapeHtml(formatCurrency(receipt.balance))}</td></tr>
          <tr><td>Payment Method</td><td>${escapeHtml(receipt.payment_method)}</td></tr>
          <tr><td>Sales Representative</td><td>${escapeHtml(receipt.sales_representative)}</td></tr>
          <tr><td>Notes/Remarks</td><td>${escapeHtml(receipt.notes || '')}</td></tr>
        </table>
        <section class="signatures"><div class="line">Customer Signature</div><div class="line">Authorized Signature</div></section>
      </body>
    </html>
  `);
  win.document.close();
  win.focus();
  win.print();
}

createRoot(document.getElementById('root')).render(<App />);
