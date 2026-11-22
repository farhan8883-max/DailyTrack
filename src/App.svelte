<script>
	import { onMount } from 'svelte';
	import { createClient } from '@supabase/supabase-js';

	/* =====================================================
	   DAILY TRACKING — Svelte 5 (runes), 1 file
	   Data tersimpan di database Supabase (per akun).
	   + Login/Register estetik
	   + Efek latar unik per tema (canvas + CSS)
	===================================================== */

	/* ---------- TEMA ---------- */
	const themes = [
		{ id: 'midnight', name: 'Midnight', a: '#5eead4', b: '#0a1020' },
		{ id: 'sakura', name: 'Sakura', a: '#e8537a', b: '#fff4f6' },
		{ id: 'forest', name: 'Forest', a: '#d9f27a', b: '#0e2219' },
		{ id: 'sunset', name: 'Sunset', a: '#ffb36b', b: '#25102d' }
	];

	/* ---------- HELPER ---------- */
	const pad = (n) => String(n).padStart(2, '0');
	const ymd = (d) => `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())}`;
	const parse = (s) => new Date(s + 'T00:00:00');
	const shiftDate = (s, n) => {
		const d = parse(s);
		d.setDate(d.getDate() + n);
		return ymd(d);
	};
	const uid = () => Date.now().toString(36) + Math.random().toString(36).slice(2, 6);
	const rupiah = (n) =>
		new Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', maximumFractionDigits: 0 }).format(
			n || 0
		);
	const compact = (n) => {
		const a = Math.abs(n);
		const s = n < 0 ? '-' : '';
		if (a >= 1e9) return s + (a / 1e9).toFixed(1).replace('.0', '') + 'M';
		if (a >= 1e6) return s + (a / 1e6).toFixed(1).replace('.0', '') + 'jt';
		if (a >= 1e3) return s + Math.round(a / 1e3) + 'rb';
		return s + a;
	};
	const niceMax = (v) => {
		const p = Math.pow(10, Math.floor(Math.log10(Math.max(v, 1))));
		const f = v / p;
		return (f <= 1 ? 1 : f <= 2 ? 2 : f <= 5 ? 5 : 10) * p;
	};
	const longDate = (s) =>
		parse(s).toLocaleDateString('id-ID', { weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' });
	const shortDay = (s) => parse(s).toLocaleDateString('id-ID', { weekday: 'short' });
	const dayNum = (s) => Number(s.slice(8, 10));
	const mmss = (sec) => `${pad(Math.floor(sec / 60))}:${pad(sec % 60)}`;

	/* ---------- KATEGORI ---------- */
	const expenseCats = [
		{ n: 'Makan', e: '🍜' },
		{ n: 'Transport', e: '🚌' },
		{ n: 'Belanja', e: '🛍️' },
		{ n: 'Tagihan', e: '🧾' },
		{ n: 'Hiburan', e: '🎬' },
		{ n: 'Kesehatan', e: '💊' },
		{ n: 'Lainnya', e: '📦' }
	];
	const incomeCats = [
		{ n: 'Gaji', e: '💼' },
		{ n: 'Bonus', e: '🎁' },
		{ n: 'Usaha', e: '🏪' },
		{ n: 'Hadiah', e: '🎉' },
		{ n: 'Lainnya', e: '📦' }
	];
	const wallets = [
		{ n: 'Tunai', e: '💵' },
		{ n: 'Bank', e: '🏦' },
		{ n: 'E-Wallet', e: '📱' }
	];
	const taskCats = [
		{ n: 'Kerja', e: '💼' },
		{ n: 'Belajar', e: '📚' },
		{ n: 'Pribadi', e: '🏡' },
		{ n: 'Olahraga', e: '🏃' },
		{ n: 'Ibadah', e: '🕌' },
		{ n: 'Lainnya', e: '✨' }
	];
	const priorities = ['Tinggi', 'Sedang', 'Rendah'];
	const priRank = { Tinggi: 0, Sedang: 1, Rendah: 2 };
	const moods = [
		{ v: 1, e: '😞', l: 'Buruk' },
		{ v: 2, e: '😕', l: 'Kurang' },
		{ v: 3, e: '😐', l: 'Biasa' },
		{ v: 4, e: '🙂', l: 'Baik' },
		{ v: 5, e: '😄', l: 'Hebat' }
	];
	const catEmoji = (list, n) => (list.find((c) => c.n === n) || { e: '📦' }).e;

	const navItems = [
		{ id: 'ringkasan', label: 'Ringkasan', icon: 'home' },
		{ id: 'keuangan', label: 'Keuangan', icon: 'wallet' },
		{ id: 'kegiatan', label: 'Kegiatan', icon: 'tasks' },
		{ id: 'kebiasaan', label: 'Kebiasaan', icon: 'flame' },
		{ id: 'kesehatan', label: 'Kesehatan', icon: 'heart' }
	];

	/* ---------- STATE ---------- */
	let view = $state('ringkasan');
	let now = $state(new Date());
	let loaded = $state(false);
	let selectedDate = $state(ymd(new Date()));
	let showSettings = $state(false);
	let toast = $state('');
	let toastTimer;

	let settings = $state({ name: '', theme: 'midnight', waterGoal: 8, sleepGoal: 8, focusMin: 25 });
	let tx = $state([]); // {id,type,amount,category,wallet,note,date}
	let budgets = $state({}); // { kategori: nominal }
	let savings = $state([]); // {id,name,target,saved,emoji}
	let tasks = $state([]); // {id,title,time,category,pri,date,done}
	let habits = $state([]); // {id,name,emoji,days:{}}
	let health = $state({}); // { date: {water,sleep,mood,workout,weight} }
	let journal = $state({}); // { date: 'teks' }
	let focus = $state({}); // { date: {n,min} }

	/* form */
	let txType = $state('out');
	let txAmount = $state('');
	let txCat = $state('Makan');
	let txWallet = $state('Tunai');
	let txNote = $state('');
	let txFilter = $state('all');
	let txQuery = $state('');

	let taskTitle = $state('');
	let taskTime = $state('');
	let taskCat = $state('Pribadi');
	let taskPri = $state('Sedang');
	let taskFilter = $state('all');

	let habitName = $state('');
	let habitEmoji = $state('⭐');

	let goalName = $state('');
	let goalTarget = $state('');
	let goalEmoji = $state('🎯');
	let deposit = $state({});

	/* timer fokus */
	let timerMode = $state('focus');
	let timerLeft = $state(25 * 60);
	let running = $state(false);
	let endAt = 0;

	/* lebar grafik (responsif) */
	let cfW = $state(600);
	let mbW = $state(500);
	let moW = $state(500);

	/* ---------- TURUNAN: UMUM ---------- */
	let theme = $derived(settings.theme);
	let waterGoal = $derived(settings.waterGoal || 8);
	let sleepGoal = $derived(settings.sleepGoal || 8);
	let focusMin = $derived(settings.focusMin || 25);
	let todayKey = $derived(ymd(now));
	let isToday = $derived(selectedDate === todayKey);
	let monthKey = $derived(selectedDate.slice(0, 7));
	let monthLabel = $derived(parse(selectedDate).toLocaleDateString('id-ID', { month: 'long', year: 'numeric' }));
	let clock = $derived(`${pad(now.getHours())}:${pad(now.getMinutes())}`);
	let seconds = $derived(pad(now.getSeconds()));
	let hour = $derived(now.getHours());
	let greeting = $derived(
		hour < 11 ? 'Selamat pagi' : hour < 15 ? 'Selamat siang' : hour < 18 ? 'Selamat sore' : 'Selamat malam'
	);
	let days7 = $derived(Array.from({ length: 7 }, (_, i) => shiftDate(selectedDate, i - 6)));
	let days14 = $derived(Array.from({ length: 14 }, (_, i) => shiftDate(selectedDate, i - 13)));
	let labels7 = $derived(days7.map(shortDay));

	/* ---------- TURUNAN: KEUANGAN ---------- */
	const sum = (list, type) => list.filter((t) => t.type === type).reduce((s, t) => s + t.amount, 0);
	let cats = $derived(txType === 'in' ? incomeCats : expenseCats);
	let dayTx = $derived(tx.filter((t) => t.date === selectedDate));
	let monthTx = $derived(tx.filter((t) => t.date.startsWith(monthKey)));
	let monthIn = $derived(sum(monthTx, 'in'));
	let monthOut = $derived(sum(monthTx, 'out'));
	let balance = $derived(sum(tx, 'in') - sum(tx, 'out'));
	let walletBal = $derived(
		wallets.map((w) => {
			const list = tx.filter((t) => t.wallet === w.n);
			return { ...w, bal: sum(list, 'in') - sum(list, 'out') };
		})
	);
	let totalBudget = $derived(Object.values(budgets).reduce((s, v) => s + (Number(v) || 0), 0));
	let budgetRows = $derived(
		expenseCats.map((c) => {
			const spent = monthTx.filter((t) => t.type === 'out' && t.category === c.n).reduce((s, t) => s + t.amount, 0);
			const limit = Number(budgets[c.n]) || 0;
			return { ...c, spent, limit, pct: limit ? Math.round((spent / limit) * 100) : 0 };
		})
	);
	let breakdown = $derived(
		expenseCats
			.map((c) => ({ name: c.n, e: c.e, val: budgetRows.find((b) => b.n === c.n).spent }))
			.filter((x) => x.val > 0)
			.sort((a, b) => b.val - a.val)
	);
	let donut = $derived.by(() => {
		const total = breakdown.reduce((s, b) => s + b.val, 0) || 1;
		let acc = 0;
		return breakdown.map((b, i) => {
			const frac = b.val / total;
			const seg = { ...b, frac, off: acc, color: `var(--c${(i % 6) + 1})` };
			acc += frac;
			return seg;
		});
	});
	let listTx = $derived(
		monthTx
			.filter(
				(t) =>
					(txFilter === 'all' || t.type === txFilter) &&
					(!txQuery.trim() || `${t.note} ${t.category}`.toLowerCase().includes(txQuery.trim().toLowerCase()))
			)
			.sort((a, b) => b.date.localeCompare(a.date) || b.id.localeCompare(a.id))
	);
	let flow = $derived(
		days14.map((d) => {
			const l = tx.filter((t) => t.date === d);
			return { d, in: sum(l, 'in'), out: sum(l, 'out') };
		})
	);
	let cf = $derived.by(() => {
		const W = Math.max(cfW, 240);
		const H = 200;
		const L = 42, R = 10, T = 12, B = 26;
		const iw = W - L - R;
		const ih = H - T - B;
		const max = niceMax(Math.max(...flow.map((f) => Math.max(f.in, f.out)), 1));
		const x = (i) => L + (i / (flow.length - 1)) * iw;
		const y = (v) => T + ih - (v / max) * ih;
		const mk = (key) => {
			const pts = flow.map((f, i) => [x(i), y(f[key])]);
			const d = pts.map((p, i) => (i ? 'L' : 'M') + p[0].toFixed(1) + ' ' + p[1].toFixed(1)).join(' ');
			const area = `${d} L ${pts[pts.length - 1][0].toFixed(1)} ${T + ih} L ${pts[0][0].toFixed(1)} ${T + ih} Z`;
			return { d, area, pts };
		};
		const grid = [0, 1, 2, 3].map((i) => ({ y: T + ih - (i / 3) * ih, label: compact((max * i) / 3) }));
		return { W, H, L, T, ih, x, out: mk('out'), inc: mk('in'), grid };
	});
	let months6 = $derived.by(() => {
		const [y, m] = monthKey.split('-').map(Number);
		return Array.from({ length: 6 }, (_, i) => {
			const d = new Date(y, m - 1 - (5 - i), 1);
			const key = `${d.getFullYear()}-${pad(d.getMonth() + 1)}`;
			const list = tx.filter((t) => t.date.startsWith(key));
			return {
				key,
				label: d.toLocaleDateString('id-ID', { month: 'short' }),
				in: sum(list, 'in'),
				out: sum(list, 'out')
			};
		});
	});
	let mb = $derived.by(() => {
		const W = Math.max(mbW, 240);
		const H = 200;
		const L = 42, R = 10, T = 12, B = 26;
		const iw = W - L - R;
		const ih = H - T - B;
		const max = niceMax(Math.max(...months6.map((m) => Math.max(m.in, m.out)), 1));
		const bw = iw / months6.length;
		const grid = [0, 1, 2, 3].map((i) => ({ y: T + ih - (i / 3) * ih, label: compact((max * i) / 3) }));
		const bars = months6.map((m, i) => ({
			label: m.label,
			cur: m.key === monthKey,
			x0: L + i * bw,
			xi: L + i * bw + bw * 0.14,
			xo: L + i * bw + bw * 0.52,
			w: bw * 0.34,
			hi: (m.in / max) * ih,
			ho: (m.out / max) * ih,
			yb: T + ih,
			in: m.in,
			out: m.out
		}));
		return { W, H, L, grid, bars, bw };
	});

	/* ---------- TURUNAN: KEGIATAN ---------- */
	let dayTasksAll = $derived(tasks.filter((t) => t.date === selectedDate));
	let dayTasks = $derived(
		dayTasksAll
			.filter((t) => taskFilter === 'all' || (taskFilter === 'done' ? t.done : !t.done))
			.sort(
				(a, b) =>
					(a.time || '99:99').localeCompare(b.time || '99:99') ||
					priRank[a.pri || 'Sedang'] - priRank[b.pri || 'Sedang']
			)
	);
	let doneCount = $derived(dayTasksAll.filter((t) => t.done).length);
	let progress = $derived(dayTasksAll.length ? Math.round((doneCount / dayTasksAll.length) * 100) : 0);
	let pendingCount = $derived(dayTasksAll.length - doneCount);
	let weekTasks = $derived(days7.map((d) => tasks.filter((t) => t.date === d && t.done).length));

	/* ---------- TURUNAN: KEBIASAAN ---------- */
	let habitsDone = $derived(habits.filter((h) => h.days[selectedDate]).length);
	let habitStats = $derived(
		habits.map((h) => {
			let c = 0;
			for (let i = 0; i < 30; i++) if (h.days[shiftDate(selectedDate, -i)]) c++;
			return { id: h.id, pct: Math.round((c / 30) * 100), c };
		})
	);
	let heat = $derived.by(() => {
		const map = {};
		tasks.forEach((t) => {
			if (t.done) map[t.date] = (map[t.date] || 0) + 1;
		});
		habits.forEach((h) =>
			Object.keys(h.days).forEach((d) => {
				map[d] = (map[d] || 0) + 1;
			})
		);
		const end = parse(todayKey);
		const dow = (end.getDay() + 6) % 7;
		const start = new Date(end);
		start.setDate(end.getDate() - dow - 25 * 7);
		const cells = [];
		let total = 0;
		for (let i = 0; i < 26 * 7; i++) {
			const d = new Date(start);
			d.setDate(start.getDate() + i);
			const k = ymd(d);
			const c = map[k] || 0;
			if (k <= todayKey) total += c;
			cells.push({ k, c, future: k > todayKey, lvl: c === 0 ? 0 : c < 2 ? 1 : c < 4 ? 2 : c < 6 ? 3 : 4 });
		}
		return { cells, total };
	});

	/* ---------- TURUNAN: KESEHATAN ---------- */
	let h = $derived(health[selectedDate] || {});
	let water = $derived(h.water || 0);
	let sleepVal = $derived(h.sleep ?? '');
	let moodVal = $derived(h.mood || 0);
	let weekSleep = $derived(days7.map((d) => health[d]?.sleep || 0));
	let moodSeries = $derived(days14.map((d) => health[d]?.mood ?? null));
	let mo = $derived.by(() => {
		const W = Math.max(moW, 240);
		const H = 170;
		const L = 30, R = 12, T = 14, B = 26;
		const iw = W - L - R;
		const ih = H - T - B;
		const x = (i) => L + (i / (moodSeries.length - 1)) * iw;
		const y = (v) => T + ih - ((v - 1) / 4) * ih;
		const pts = moodSeries.map((v, i) => (v == null || v === 0 ? null : [x(i), y(v), v]));
		let d = '';
		let pen = false;
		pts.forEach((p) => {
			if (!p) {
				pen = false;
				return;
			}
			d += (pen ? 'L' : 'M') + p[0].toFixed(1) + ' ' + p[1].toFixed(1) + ' ';
			pen = true;
		});
		const grid = [1, 2, 3, 4, 5].map((v) => ({ y: y(v), e: moods[v - 1].e }));
		return { W, H, L, T, ih, x, d, pts, grid };
	});
	let journalRecent = $derived(
		Object.entries(journal)
			.filter(([, v]) => v && v.trim())
			.sort((a, b) => b[0].localeCompare(a[0]))
			.slice(0, 4)
	);

	/* ---------- SKOR HARIAN ---------- */
	let score = $derived.by(() => {
		const parts = [];
		if (dayTasksAll.length) parts.push(progress);
		if (habits.length) parts.push((habitsDone / habits.length) * 100);
		if (h.water != null) parts.push(Math.min(100, (water / waterGoal) * 100));
		if (h.sleep != null) parts.push(Math.min(100, (h.sleep / sleepGoal) * 100));
		return parts.length ? Math.round(parts.reduce((a, b) => a + b, 0) / parts.length) : 0;
	});
	let scoreText = $derived(
		score >= 80 ? 'Banyak hal sudah tercatat hari ini.' : score >= 50 ? 'Progres hari ini mulai terlihat.' : 'Mulai dari hal kecil yang ingin kamu catat.'
	);

	/* ---------- AKSI: KEUANGAN ---------- */
	function setType(t) {
		txType = t;
		txCat = (t === 'in' ? incomeCats : expenseCats)[0].n;
	}
	function addTx() {
		const amount = Number(txAmount);
		if (!amount || amount <= 0) return;
		tx = [
			{
				id: uid(),
				type: txType,
				amount,
				category: txCat,
				wallet: txWallet,
				note: txNote.trim(),
				date: selectedDate
			},
			...tx
		];
		txAmount = '';
		txNote = '';
		notify('Transaksi tersimpan');
	}
	const delTx = (id) => { if (confirm('Hapus transaksi ini?')) tx = tx.filter((t) => t.id !== id); };

	function addGoal() {
		const target = Number(goalTarget);
		if (!goalName.trim() || !target) return;
		savings = [...savings, { id: uid(), name: goalName.trim(), target, saved: 0, emoji: goalEmoji || '🎯' }];
		goalName = '';
		goalTarget = '';
		notify('Target tabungan dibuat');
	}
	function addDeposit(id) {
		const v = Number(deposit[id]);
		if (!v) return;
		savings = savings.map((g) => (g.id === id ? { ...g, saved: Math.max(0, g.saved + v) } : g));
		deposit[id] = '';
	}
	const delGoal = (id) => { if (confirm('Hapus target tabungan ini?')) savings = savings.filter((g) => g.id !== id); };

	function exportCSV() {
		const esc = (s) => `"${String(s ?? '').replace(/"/g, '""')}"`;
		const rows = [['Tanggal', 'Jenis', 'Kategori', 'Dompet', 'Catatan', 'Jumlah'].join(',')];
		[...tx]
			.sort((a, b) => a.date.localeCompare(b.date))
			.forEach((t) =>
				rows.push(
					[t.date, t.type === 'in' ? 'Pemasukan' : 'Pengeluaran', esc(t.category), esc(t.wallet), esc(t.note), t.amount].join(',')
				)
			);
		download('transaksi.csv', rows.join('\n'), 'text/csv');
	}

	/* ---------- AKSI: KEGIATAN ---------- */
	function addTask() {
		if (!taskTitle.trim()) return;
		tasks = [
			...tasks,
			{
				id: uid(),
				title: taskTitle.trim(),
				time: taskTime,
				category: taskCat,
				pri: taskPri,
				date: selectedDate,
				done: false
			}
		];
		taskTitle = '';
		taskTime = '';
	}
	const toggleTask = (id) => (tasks = tasks.map((t) => (t.id === id ? { ...t, done: !t.done } : t)));
	const delTask = (id) => { if (confirm('Hapus kegiatan ini?')) tasks = tasks.filter((t) => t.id !== id); };
	function carryOver() {
		const next = shiftDate(selectedDate, 1);
		let n = 0;
		tasks = tasks.map((t) => {
			if (t.date === selectedDate && !t.done) {
				n++;
				return { ...t, date: next };
			}
			return t;
		});
		notify(n ? `${n} kegiatan dipindah ke besok` : 'Tidak ada kegiatan yang tertunda');
	}

	/* ---------- AKSI: TIMER ---------- */
	const dur = (m) => ({ focus: focusMin, short: 5, long: 15 })[m] * 60;
	function setMode(m) {
		timerMode = m;
		running = false;
		timerLeft = dur(m);
	}
	function toggleTimer() {
		if (running) {
			running = false;
		} else {
			if (timerLeft <= 0) timerLeft = dur(timerMode);
			endAt = Date.now() + timerLeft * 1000;
			running = true;
		}
	}
	function resetTimer() {
		running = false;
		timerLeft = dur(timerMode);
	}
	function beep() {
		try {
			const C = window.AudioContext || window.webkitAudioContext;
			const a = new C();
			const o = a.createOscillator();
			const g = a.createGain();
			o.connect(g);
			g.connect(a.destination);
			o.frequency.value = 880;
			g.gain.value = 0.05;
			o.start();
			setTimeout(() => {
				o.stop();
				a.close();
			}, 450);
		} catch (e) {}
	}
	function finishTimer() {
		beep();
		if (timerMode === 'focus') {
			const cur = focus[selectedDate] || { n: 0, min: 0 };
			focus[selectedDate] = { n: cur.n + 1, min: cur.min + focusMin };
			notify('Sesi fokus selesai. Waktunya istirahat!');
		} else {
			notify('Istirahat selesai.');
		}
		timerLeft = dur(timerMode);
	}
	$effect(() => {
		if (!running) return;
		const id = setInterval(() => {
			const left = Math.max(0, Math.round((endAt - Date.now()) / 1000));
			timerLeft = left;
			if (left === 0) {
				running = false;
				finishTimer();
			}
		}, 250);
		return () => clearInterval(id);
	});
	let timerPct = $derived(Math.round((1 - timerLeft / dur(timerMode)) * 100));

	/* ---------- AKSI: KEBIASAAN ---------- */
	function addHabit() {
		if (!habitName.trim()) return;
		habits = [...habits, { id: uid(), name: habitName.trim(), emoji: habitEmoji || '⭐', days: {} }];
		habitName = '';
	}
	function toggleHabit(id, d) {
		habits = habits.map((x) => {
			if (x.id !== id) return x;
			const days = { ...x.days };
			if (days[d]) delete days[d];
			else days[d] = true;
			return { ...x, days };
		});
	}
	const delHabit = (id) => { if (confirm('Hapus kebiasaan ini beserta riwayatnya?')) habits = habits.filter((x) => x.id !== id); };
	function streak(x, today) {
		let d = x.days[today] ? today : shiftDate(today, -1);
		let n = 0;
		while (x.days[d]) {
			n++;
			d = shiftDate(d, -1);
		}
		return n;
	}

	/* ---------- AKSI: KESEHATAN ---------- */
	function setH(key, val) {
		health[selectedDate] = { ...(health[selectedDate] || {}), [key]: val };
	}
	const numOrNull = (v) => (v === '' || v == null ? null : Number(v));

	/* ---------- AKSI: UMUM ---------- */
	const go = (n) => (selectedDate = shiftDate(selectedDate, n));
	function notify(msg) {
		toast = msg;
		clearTimeout(toastTimer);
		toastTimer = setTimeout(() => (toast = ''), 2400);
	}
	function download(name, text, type) {
		const blob = new Blob([text], { type });
		const a = document.createElement('a');
		a.href = URL.createObjectURL(blob);
		a.download = name;
		a.click();
		setTimeout(() => URL.revokeObjectURL(a.href), 500);
	}
	function collect() {
		return { tx, budgets, savings, tasks, habits, health, journal, focus, settings };
	}
	function applyData(d) {
		tx = d.tx || [];
		budgets = d.budgets || {};
		savings = d.savings || [];
		tasks = (d.tasks || []).map((t) => ({ ...t, pri: t.pri || 'Sedang' }));
		habits = d.habits || [];
		health = d.health || {};
		journal = d.journal || {};
		focus = d.focus || {};
		if (d.settings) settings = { ...settings, ...d.settings };
		else if (d.theme) settings.theme = d.theme;
	}
	function backup() {
		download(`daily-tracking-${todayKey}.json`, JSON.stringify(collect(), null, 2), 'application/json');
		notify('Cadangan diunduh');
	}
	function restore(e) {
		const f = e.target.files?.[0];
		if (!f) return;
		const r = new FileReader();
		r.onload = () => {
			try {
				const parsed = JSON.parse(r.result);
				if (!parsed || typeof parsed !== 'object' || Array.isArray(parsed)) throw new Error('Format tidak valid');
				for (const key of ['tx', 'tasks', 'habits', 'savings']) {
					if (parsed[key] != null && !Array.isArray(parsed[key])) throw new Error('Data tidak valid');
				}
				applyData(parsed);
				if (!habits.length) habits = defaultHabits();
				notify('Data berhasil dipulihkan');
			} catch (err) {
				notify('File cadangan tidak valid');
			}
		};
		r.readAsText(f);
		e.target.value = '';
	}
	function resetAll() {
		if (!confirm('Hapus semua data? Tindakan ini tidak bisa dibatalkan.')) return;
		const keep = settings;
		applyData({});
		settings = keep;
		habits = defaultHabits();
		notify('Semua data dihapus');
	}
	const defaultHabits = () => [
		{ id: uid(), name: 'Minum air putih', emoji: '💧', days: {} },
		{ id: uid(), name: 'Olahraga', emoji: '🏃', days: {} },
		{ id: uid(), name: 'Baca buku', emoji: '📖', days: {} }
	];

	function seedDemo() {
		let seed = 11;
		const rnd = () => (seed = (seed * 16807) % 2147483647) / 2147483647;
		const pick = (a) => a[Math.floor(rnd() * a.length)];
		const outs = [
			['Makan', 15000, 55000, ['Makan siang', 'Kopi & roti', 'Makan malam']],
			['Transport', 10000, 35000, ['Ojek online', 'Bensin', 'Parkir']],
			['Belanja', 40000, 220000, ['Belanja bulanan', 'Perlengkapan rumah']],
			['Hiburan', 25000, 100000, ['Nonton', 'Langganan streaming']],
			['Tagihan', 50000, 180000, ['Listrik', 'Internet', 'Air']],
			['Kesehatan', 20000, 90000, ['Vitamin', 'Obat']]
		];
		const t = [];
		for (let i = -150; i <= 0; i++) {
			const d = shiftDate(todayKey, i);
			const dom = dayNum(d);
			const k = rnd() < 0.6 ? 1 + (rnd() < 0.4 ? 1 : 0) : 0;
			for (let j = 0; j < k; j++) {
				const o = pick(outs);
				t.push({
					id: uid() + j + i,
					type: 'out',
					amount: Math.round((o[1] + rnd() * (o[2] - o[1])) / 1000) * 1000,
					category: o[0],
					wallet: pick(wallets).n,
					note: pick(o[3]),
					date: d
				});
			}
			if (dom === 1) t.push({ id: uid() + 'g' + i, type: 'in', amount: 6000000, category: 'Gaji', wallet: 'Bank', note: 'Gaji bulanan', date: d });
			if (dom === 15) t.push({ id: uid() + 'u' + i, type: 'in', amount: 600000 + Math.round(rnd() * 6) * 100000, category: 'Usaha', wallet: 'E-Wallet', note: 'Proyek sampingan', date: d });
		}
		tx = t;
		budgets = { Makan: 1200000, Transport: 500000, Belanja: 800000, Hiburan: 300000, Tagihan: 600000 };
		savings = [
			{ id: uid(), name: 'Dana darurat', target: 10000000, saved: 3500000, emoji: '🛟' },
			{ id: uid(), name: 'Liburan', target: 4000000, saved: 1200000, emoji: '🏝️' }
		];
		const titles = [
			['Rapat tim', 'Kerja', 'Tinggi', '09:00'],
			['Belajar Svelte', 'Belajar', 'Sedang', '13:00'],
			['Olahraga sore', 'Olahraga', 'Sedang', '16:30'],
			['Bayar tagihan', 'Pribadi', 'Tinggi', ''],
			['Baca buku 30 menit', 'Pribadi', 'Rendah', '21:00']
		];
		const tk = [];
		for (let i = -20; i <= 1; i++) {
			const d = shiftDate(todayKey, i);
			titles.forEach((x, idx) => {
				if (rnd() < 0.75 || i >= 0)
					tk.push({ id: uid() + idx + i, title: x[0], category: x[1], pri: x[2], time: x[3], date: d, done: i < 0 ? rnd() < 0.75 : i === 0 && idx < 2 });
			});
		}
		tasks = tk;
		habits = (habits.length ? habits : defaultHabits()).map((x) => {
			const days = {};
			for (let i = -150; i <= 0; i++) if (rnd() < 0.62) days[shiftDate(todayKey, i)] = true;
			return { ...x, days };
		});
		const hl = {};
		for (let i = -20; i <= 0; i++)
			hl[shiftDate(todayKey, i)] = {
				water: 4 + Math.floor(rnd() * 5),
				sleep: Math.round((5.5 + rnd() * 3) * 2) / 2,
				mood: 2 + Math.floor(rnd() * 4),
				workout: rnd() < 0.5 ? 20 + Math.floor(rnd() * 4) * 10 : 0
			};
		health = hl;
		journal = { [todayKey]: 'Hari yang produktif. Bersyukur untuk kesehatan dan waktu bersama keluarga.' };
		notify('Data contoh dimuat');
	}

	/* =====================================================
	   EFEK LATAR PER TEMA
	   midnight : bintang + bintang jatuh + aurora
	   sakura   : kelopak sakura berjatuhan
	   forest   : kunang-kunang + sinar matahari + kabut
	   sunset   : bara api + matahari terbenam + ombak
	===================================================== */
	let fxCanvas;
	let fxCtx;
	let fxW = 0, fxH = 0;
	let fxItems = [];
	let fxShoots = [];
	let fxNext = 2;
	let fxTime = 0;
	let fxLast = 0;
	let fxRaf = 0;
	let fxMx = 0, fxMy = 0;
	let fxReduced = false;
	let fxReady = false;
	const fxRnd = (a, b) => a + Math.random() * (b - a);

	function fxSeed() {
		const small = fxW < 700;
		fxItems = [];
		fxShoots = [];
		if (theme === 'midnight') {
			const n = Math.min(small ? 70 : 150, Math.round((fxW * fxH) / 9000));
			for (let i = 0; i < n; i++)
				fxItems.push({ x: fxRnd(0, fxW), y: fxRnd(0, fxH), r: fxRnd(0.4, 1.7), sp: fxRnd(0.8, 2.6), ph: fxRnd(0, 6.3), d: fxRnd(0.2, 1) });
		} else if (theme === 'sakura') {
			const n = small ? 18 : 34;
			for (let i = 0; i < n; i++) {
				const q = Math.random();
				fxItems.push({
					x: fxRnd(0, fxW), y: fxRnd(-fxH, fxH), s: fxRnd(0.7, 1.5), vy: fxRnd(28, 55), vx: fxRnd(-10, 8),
					rot: fxRnd(0, 6.3), vr: fxRnd(-1.2, 1.2), sw: fxRnd(0.6, 1.4), ph: fxRnd(0, 6.3), fl: fxRnd(1, 2.2),
					hue: q < 0.4 ? '#f48fb1' : q < 0.7 ? '#f8bbd0' : '#e8537a', a: fxRnd(0.5, 0.9)
				});
			}
		} else if (theme === 'forest') {
			const n = small ? 24 : 46;
			for (let i = 0; i < n; i++)
				fxItems.push({ x: fxRnd(0, fxW), y: fxRnd(0, fxH), vx: fxRnd(-8, 8), vy: fxRnd(-8, 8), r: fxRnd(1.4, 3), sp: fxRnd(0.7, 2), ph: fxRnd(0, 6.3) });
		} else {
			const n = small ? 36 : 70;
			const pal = ['255,179,107', '255,127,158', '255,217,138'];
			for (let i = 0; i < n; i++)
				fxItems.push({ x: fxRnd(0, fxW), y: fxRnd(0, fxH), vy: fxRnd(14, 48), r: fxRnd(1, 3.2), ph: fxRnd(0, 6.3), sw: fxRnd(0.5, 1.5), c: pal[(Math.random() * 3) | 0] });
		}
	}
	function fxResize() {
		if (!fxCanvas) return;
		const dpr = Math.min(window.devicePixelRatio || 1, 2);
		fxW = window.innerWidth;
		fxH = window.innerHeight;
		fxCanvas.width = fxW * dpr;
		fxCanvas.height = fxH * dpr;
		fxCanvas.style.width = fxW + 'px';
		fxCanvas.style.height = fxH + 'px';
		fxCtx.setTransform(dpr, 0, 0, dpr, 0, 0);
		fxSeed();
	}
	function fxMidnight(dt) {
		for (const s of fxItems) {
			const a = 0.25 + 0.75 * (0.5 + 0.5 * Math.sin(fxTime * s.sp + s.ph));
			fxCtx.fillStyle = `rgba(205,230,255,${Math.min(1, a * s.d + 0.1)})`;
			fxCtx.beginPath();
			fxCtx.arc(s.x + fxMx * 14 * s.d, s.y + fxMy * 14 * s.d, s.r, 0, 6.283);
			fxCtx.fill();
		}
		fxNext -= dt;
		if (fxNext <= 0 && !fxReduced) {
			fxNext = fxRnd(2.5, 6);
			const ang = fxRnd(0.45, 0.75);
			const v = fxRnd(520, 760);
			fxShoots.push({ x: fxRnd(fxW * 0.15, fxW), y: fxRnd(0, fxH * 0.4), vx: -Math.cos(ang) * v, vy: Math.sin(ang) * v, life: 1 });
		}
		fxShoots = fxShoots.filter((s) => s.life > 0);
		for (const s of fxShoots) {
			s.x += s.vx * dt;
			s.y += s.vy * dt;
			s.life -= dt * 1.1;
			const tx0 = s.x - s.vx * 0.16;
			const ty0 = s.y - s.vy * 0.16;
			const g = fxCtx.createLinearGradient(tx0, ty0, s.x, s.y);
			g.addColorStop(0, 'rgba(94,234,212,0)');
			g.addColorStop(1, `rgba(220,255,250,${Math.max(s.life, 0)})`);
			fxCtx.strokeStyle = g;
			fxCtx.lineWidth = 1.8;
			fxCtx.lineCap = 'round';
			fxCtx.beginPath();
			fxCtx.moveTo(tx0, ty0);
			fxCtx.lineTo(s.x, s.y);
			fxCtx.stroke();
		}
	}
	function fxSakura(dt) {
		for (const p of fxItems) {
			p.y += p.vy * dt;
			p.x += (p.vx + Math.sin(fxTime * p.sw + p.ph) * 22) * dt;
			p.rot += p.vr * dt;
			if (p.y > fxH + 20) { p.y = -20; p.x = fxRnd(0, fxW); }
			if (p.x > fxW + 30) p.x = -30;
			if (p.x < -30) p.x = fxW + 30;
			fxCtx.save();
			fxCtx.translate(p.x, p.y);
			fxCtx.rotate(p.rot);
			fxCtx.scale(p.s * (0.55 + 0.45 * Math.cos(fxTime * p.fl + p.ph)), p.s);
			fxCtx.globalAlpha = p.a;
			fxCtx.fillStyle = p.hue;
			fxCtx.beginPath();
			fxCtx.moveTo(0, -9);
			fxCtx.bezierCurveTo(9, -9, 10, 5, 0, 10);
			fxCtx.bezierCurveTo(-10, 5, -9, -9, 0, -9);
			fxCtx.fill();
			fxCtx.restore();
		}
		fxCtx.globalAlpha = 1;
	}
	function fxForest(dt) {
		fxCtx.globalCompositeOperation = 'lighter';
		for (const f of fxItems) {
			f.vx = Math.max(-18, Math.min(18, f.vx + fxRnd(-1, 1) * 40 * dt));
			f.vy = Math.max(-18, Math.min(18, f.vy + fxRnd(-1, 1) * 40 * dt));
			f.x += f.vx * dt;
			f.y += f.vy * dt;
			if (f.x < -10) f.x = fxW + 10;
			if (f.x > fxW + 10) f.x = -10;
			if (f.y < -10) f.y = fxH + 10;
			if (f.y > fxH + 10) f.y = -10;
			const a = Math.pow(0.5 + 0.5 * Math.sin(fxTime * f.sp + f.ph), 2);
			const R = f.r * 9;
			const g = fxCtx.createRadialGradient(f.x, f.y, 0, f.x, f.y, R);
			g.addColorStop(0, `rgba(235,255,150,${0.85 * a})`);
			g.addColorStop(0.25, `rgba(217,242,122,${0.3 * a})`);
			g.addColorStop(1, 'rgba(217,242,122,0)');
			fxCtx.fillStyle = g;
			fxCtx.fillRect(f.x - R, f.y - R, R * 2, R * 2);
		}
		fxCtx.globalCompositeOperation = 'source-over';
	}
	function fxSunset(dt) {
		fxCtx.globalCompositeOperation = 'lighter';
		for (const e of fxItems) {
			e.y -= e.vy * dt;
			e.x += Math.sin(fxTime * e.sw + e.ph) * 16 * dt;
			if (e.y < -10) { e.y = fxH + 10; e.x = fxRnd(0, fxW); }
			const k = Math.max(0, Math.min(1, e.y / fxH));
			const a = (0.15 + 0.75 * (1 - k)) * (0.6 + 0.4 * Math.sin(fxTime * 3 + e.ph));
			const R = e.r * 4;
			const g = fxCtx.createRadialGradient(e.x, e.y, 0, e.x, e.y, R);
			g.addColorStop(0, `rgba(${e.c},${Math.max(a, 0)})`);
			g.addColorStop(1, `rgba(${e.c},0)`);
			fxCtx.fillStyle = g;
			fxCtx.fillRect(e.x - R, e.y - R, R * 2, R * 2);
		}
		fxCtx.globalCompositeOperation = 'source-over';
	}
	function fxFrame(ts) {
		const dt = Math.min(0.05, (ts - fxLast) / 1000 || 0.016);
		fxLast = ts;
		fxTime += dt;
		fxCtx.clearRect(0, 0, fxW, fxH);
		if (theme === 'midnight') fxMidnight(dt);
		else if (theme === 'sakura') fxSakura(dt);
		else if (theme === 'forest') fxForest(dt);
		else fxSunset(dt);
		if (!fxReduced) fxRaf = requestAnimationFrame(fxFrame);
	}
	const fxMove = (e) => {
		fxMx = e.clientX / window.innerWidth - 0.5;
		fxMy = e.clientY / window.innerHeight - 0.5;
	};
	onMount(() => {
		if (!fxCanvas) return;
		fxCtx = fxCanvas.getContext('2d');
		fxReduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
		fxResize();
		fxReady = true;
		window.addEventListener('resize', fxResize);
		window.addEventListener('pointermove', fxMove, { passive: true });
		fxRaf = requestAnimationFrame(fxFrame);
		return () => {
			cancelAnimationFrame(fxRaf);
			window.removeEventListener('resize', fxResize);
			window.removeEventListener('pointermove', fxMove);
		};
	});
	/* ganti tema → isi ulang partikel */
	$effect(() => {
		theme;
		if (fxReady) {
			fxSeed();
			if (fxReduced) requestAnimationFrame(fxFrame);
		}
	});

	/* =====================================================
	   DATABASE — Supabase (PostgreSQL)
	   Skema: lihat schema.sql. Tanpa .env, halaman login
	   menampilkan petunjuk konfigurasi.
	===================================================== */
	const SB_URL = import.meta.env.VITE_SUPABASE_URL;
	const SB_KEY = import.meta.env.VITE_SUPABASE_ANON_KEY;
	const sb = SB_URL && SB_KEY ? createClient(SB_URL, SB_KEY) : null;

	let user = $state(null);
	let authReady = $state(false);
	let syncState = $state(sb ? 'offline' : 'disabled'); // disabled | offline | pulling | idle | saving | error
	let authEmail = $state('');
	let authPass = $state('');
	let authMode = $state('login'); // login | register
	let authMessage = $state('');
	let authError = $state('');
	let authBusy = $state(false);
	let showPass = $state(false);
	let syncError = $state('');
	let snap = {};
	let profileSnap = '';
	let synced = false;
	let pushing = false;
	let pushAgain = false;
	let syncTimer;

	const num = (v) => (v == null ? null : Number(v));
	const asMap = (rows) => new Map(rows.map((r) => [r.id, JSON.stringify(r)]));

	/* tiap tabel: get() = state → baris, to() = normalisasi baris, set() = baris → state */
	const defs = [
		{
			t: 'transactions',
			get: () => tx,
			to: (r) => ({ id: r.id, type: r.type, amount: Number(r.amount), category: r.category, wallet: r.wallet || 'Tunai', note: r.note || '', date: r.date }),
			set: (rows) => (tx = rows)
		},
		{
			t: 'budgets',
			get: () => Object.entries(budgets).filter(([, v]) => Number(v) > 0).map(([k, v]) => ({ id: k, amount: Number(v) })),
			to: (r) => ({ id: r.id, amount: Number(r.amount) }),
			set: (rows) => (budgets = Object.fromEntries(rows.map((r) => [r.id, r.amount])))
		},
		{
			t: 'savings',
			get: () => savings,
			to: (r) => ({ id: r.id, name: r.name, target: Number(r.target), saved: Number(r.saved), emoji: r.emoji || '🎯' }),
			set: (rows) => (savings = rows)
		},
		{
			t: 'tasks',
			get: () => tasks,
			to: (r) => ({ id: r.id, title: r.title, time: r.time || '', category: r.category || 'Lainnya', pri: r.pri || 'Sedang', date: r.date, done: !!r.done }),
			set: (rows) => (tasks = rows)
		},
		{
			t: 'habits',
			get: () => habits,
			to: (r) => ({ id: r.id, name: r.name, emoji: r.emoji || '⭐', days: { ...(r.days || {}) } }),
			set: (rows) => (habits = rows)
		},
		{
			t: 'health_logs',
			get: () => Object.entries(health).map(([d, v]) => ({ id: d, water: v.water, sleep: v.sleep, mood: v.mood, workout: v.workout })),
			to: (r) => ({ id: r.id, water: num(r.water), sleep: num(r.sleep), mood: num(r.mood), workout: num(r.workout) }),
			set: (rows) =>
				(health = Object.fromEntries(
					rows.map(({ id, ...v }) => [id, Object.fromEntries(Object.entries(v).filter(([, x]) => x != null))])
				))
		},
		{
			t: 'journal',
			get: () => Object.entries(journal).filter(([, v]) => v && v.trim()).map(([d, v]) => ({ id: d, content: v })),
			to: (r) => ({ id: r.id, content: r.content || '' }),
			set: (rows) => (journal = Object.fromEntries(rows.map((r) => [r.id, r.content])))
		},
		{
			t: 'focus_logs',
			get: () => Object.entries(focus).map(([d, v]) => ({ id: d, n: v.n || 0, minutes: v.min || 0 })),
			to: (r) => ({ id: r.id, n: Number(r.n) || 0, minutes: Number(r.minutes) || 0 }),
			set: (rows) => (focus = Object.fromEntries(rows.map((r) => [r.id, { n: r.n, min: r.minutes }])))
		}
	];

	const profileRow = () => ({
		user_id: user.id,
		name: settings.name || '',
		theme: settings.theme,
		water_goal: Number(settings.waterGoal) || 8,
		sleep_goal: Number(settings.sleepGoal) || 8,
		focus_min: Number(settings.focusMin) || 25
	});

	async function fetchAll(table) {
		const out = [];
		for (let from = 0; ; from += 1000) {
			const { data, error } = await sb.from(table).select('*').eq('user_id', user.id).order('id').range(from, from + 999);
			if (error) throw error;
			out.push(...data);
			if (data.length < 1000) break;
		}
		return out;
	}

	/* ambil data dari database */
	async function pullAll() {
		if (!sb || !user) return;
		syncState = 'pulling';
		synced = false;
		try {
			const [prof, ...lists] = await Promise.all([
				sb.from('profiles').select('*').eq('user_id', user.id).maybeSingle(),
				...defs.map((d) => fetchAll(d.t))
			]);
			if (prof.error) throw prof.error;
			const hasRemote = !!prof.data || lists.some((l) => l.length);
			if (hasRemote) {
				defs.forEach((d, i) => d.set(lists[i].map(d.to)));
				if (prof.data) {
					settings = {
						...settings,
						name: prof.data.name || '',
						theme: prof.data.theme || settings.theme,
						waterGoal: Number(prof.data.water_goal) || 8,
						sleepGoal: Number(prof.data.sleep_goal) || 8,
						focusMin: Number(prof.data.focus_min) || 25
					};
				}
				if (!habits.length) habits = defaultHabits();
				snap = {};
				defs.forEach((d) => (snap[d.t] = asMap(d.get().map(d.to))));
				profileSnap = prof.data ? JSON.stringify(profileRow()) : '';
			} else {
				/* database masih kosong → data lokal akan diunggah */
				snap = {};
				profileSnap = '';
			}
			synced = true;
			syncError = '';
			syncState = 'idle';
			if (!hasRemote) pushAll();
			else notify('Data dimuat dari database');
		} catch (e) {
			console.error(e);
			syncState = 'error';
			syncError = e?.message || String(e);
			notify('Gagal memuat: ' + syncError);
		}
	}

	/* kirim hanya baris yang berubah / dihapus */
	async function pushAll() {
		if (!sb || !user || !synced) return;
		if (pushing) {
			pushAgain = true;
			return;
		}
		pushing = true;
		syncState = 'saving';
		try {
			for (const d of defs) {
				const rows = d.get().map(d.to);
				const old = snap[d.t] || new Map();
				const next = asMap(rows);
				const changed = rows.filter((r) => old.get(r.id) !== next.get(r.id));
				const gone = [...old.keys()].filter((id) => !next.has(id));
				for (let i = 0; i < changed.length; i += 400) {
					const batch = changed.slice(i, i + 400).map((r) => ({ ...r, user_id: user.id }));
					const { error } = await sb.from(d.t).upsert(batch, { onConflict: 'user_id,id' });
					if (error) throw error;
				}
				for (let i = 0; i < gone.length; i += 200) {
					const { error } = await sb.from(d.t).delete().eq('user_id', user.id).in('id', gone.slice(i, i + 200));
					if (error) throw error;
				}
				snap[d.t] = next;
			}
			const p = profileRow();
			const ps = JSON.stringify(p);
			if (ps !== profileSnap) {
				const { error } = await sb.from('profiles').upsert({ ...p, updated_at: new Date().toISOString() }, { onConflict: 'user_id' });
				if (error) throw error;
				profileSnap = ps;
			}
			syncState = 'idle';
		} catch (e) {
			console.error(e);
			syncState = 'error';
			syncError = e?.message || String(e);
			notify('Gagal menyimpan: ' + syncError);
		}
		pushing = false;
		if (pushAgain) {
			pushAgain = false;
			pushAll();
		}
	}
	function scheduleSync() {
		if (!sb || !user || !synced) return;
		clearTimeout(syncTimer);
		syncTimer = setTimeout(pushAll, 1200);
	}

	/* ---------- AKUN ---------- */
	function setUser(u) {
		const changed = u?.id !== user?.id;
		user = u;
		if (!u) {
			synced = false;
			snap = {};
			profileSnap = '';
			syncState = sb ? 'offline' : 'disabled';
			/* bersihkan data akun sebelumnya agar tidak bocor ke akun lain */
			if (changed) {
				const keep = settings;
				applyData({});
				settings = keep;
				habits = defaultHabits();
			}
		} else if (changed) setTimeout(pullAll, 0);
	}
	async function signIn() {
		if (!sb) return;
		if (!authEmail.trim() || !authPass) {
			authError = 'Email dan kata sandi wajib diisi.';
			return;
		}
		authBusy = true;
		authError = '';
		authMessage = '';
		try {
			const { error } = await sb.auth.signInWithPassword({ email: authEmail.trim(), password: authPass });
			if (error) throw error;
			authPass = '';
		} catch (e) {
			authError = e?.message || 'Gagal masuk. Periksa email dan kata sandi.';
		} finally {
			authBusy = false;
		}
	}
	async function signUp() {
		if (!sb) return;
		if (!authEmail.trim() || authPass.length < 6) {
			authError = 'Isi email yang valid dan kata sandi minimal 6 karakter.';
			return;
		}
		authBusy = true;
		authError = '';
		authMessage = '';
		try {
			const { data, error } = await sb.auth.signUp({ email: authEmail.trim(), password: authPass });
			if (error) throw error;
			authPass = '';
			if (data.session) authMessage = 'Akun berhasil dibuat. Kamu sudah masuk.';
			else authMessage = 'Akun berhasil dibuat. Silakan cek email untuk konfirmasi, lalu masuk.';
		} catch (e) {
			const msg = String(e?.message || '').toLowerCase();
			if (msg.includes('rate limit') || msg.includes('email rate limit') || msg.includes('over_email_send_rate_limit')) {
				authError = 'Batas pengiriman email Supabase tercapai. Untuk testing, nonaktifkan Confirm email di Authentication > Sign In / Providers > Email, lalu coba daftar lagi nanti.';
			} else if (msg.includes('already registered') || msg.includes('already exists')) {
				authError = 'Email ini sudah terdaftar. Pilih tab Masuk untuk login.';
			} else {
				authError = e?.message || 'Pendaftaran gagal. Periksa pengaturan Supabase.';
			}
		} finally {
			authBusy = false;
		}
	}
	function switchAuthMode(mode) {
		authMode = mode;
		authError = '';
		authMessage = '';
		showPass = false;
	}

	async function signOut() {
		clearTimeout(syncTimer);
		await pushAll();
		await sb.auth.signOut();
		showSettings = false;
		notify('Berhasil keluar');
	}
	onMount(() => {
		if (!sb) { authReady = true; return; }
		let alive = true;
		sb.auth.getSession().then(({ data, error }) => {
			if (!alive) return;
			if (error) syncError = error.message;
			setUser(data.session?.user ?? null);
			authReady = true;
		});
		const { data } = sb.auth.onAuthStateChange((_e, session) => {
			if (alive) setUser(session?.user ?? null);
		});
		return () => { alive = false; data.subscription.unsubscribe(); };
	});

	/* ---------- INITIAL STATE ---------- */
	onMount(() => {
		habits = defaultHabits();
		timerLeft = (settings.focusMin || 25) * 60;
		loaded = true;
		const id = setInterval(() => (now = new Date()), 1000);
		return () => clearInterval(id);
	});

	/* simpan otomatis: effect ini "membaca" seluruh data supaya
	   setiap perubahan memicu sinkronisasi ke database */
	$effect(() => {
		if (!loaded) return;
		JSON.stringify(collect());
		scheduleSync();
	});
</script>

<svelte:head>
	<title>Harian · Daily Tracking</title>
	<meta name="viewport" content="width=device-width, initial-scale=1" />
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
	<link
		href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,500;12..96,700;12..96,800&family=DM+Sans:wght@400;500;700&display=swap"
		rel="stylesheet"
	/>
</svelte:head>

<svelte:window onkeydown={(e) => e.key === 'Escape' && (showSettings = false)} />

<!-- ================= SNIPPET: IKON ================= -->
{#snippet icon(name)}
	<svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
		{#if name === 'home'}
			<path d="M3 11.5 12 4l9 7.5" /><path d="M5.5 10v10h13V10" />
		{:else if name === 'wallet'}
			<path d="M3 7.5h15a3 3 0 0 1 3 3v7a3 3 0 0 1-3 3H6a3 3 0 0 1-3-3v-10z" /><path d="M3 7.5 15 4v3.5" /><circle cx="17" cy="14" r="1.1" />
		{:else if name === 'tasks'}
			<rect x="4" y="4" width="16" height="16" rx="4" /><path d="m8.5 12.2 2.5 2.5 4.6-5.2" />
		{:else if name === 'flame'}
			<path d="M12 3c.8 3.4 5 5.4 5 10a5 5 0 0 1-10 0c0-2 1-3.2 2.2-4.2.3 1.3 1 2 2 2.2C11 8.5 10.5 5.5 12 3z" />
		{:else if name === 'heart'}
			<path d="M12 20s-7-4.4-7-10a4 4 0 0 1 7-2.6A4 4 0 0 1 19 10c0 5.6-7 10-7 10z" />
		{:else if name === 'gear'}
			<circle cx="12" cy="12" r="3" /><path d="M12 3v3M12 18v3M3 12h3M18 12h3M5.6 5.6l2.1 2.1M16.3 16.3l2.1 2.1M18.4 5.6l-2.1 2.1M7.7 16.3l-2.1 2.1" />
		{/if}
	</svg>
{/snippet}

<!-- ================= SNIPPET: KOLOM MINI ================= -->
{#snippet columns(vals, labels, max, fmt, cur)}
	<div class="cols" style="--n:{vals.length}">
		{#each vals as v, i}
			<div class="col" class:cur={i === cur}>
				<span class="cv">{v ? fmt(v) : ''}</span>
				<div class="ct"><div class="cb" style="height:{Math.max((v / max) * 100, v ? 4 : 0)}%"></div></div>
				<span class="cl">{labels[i]}</span>
			</div>
		{/each}
	</div>
{/snippet}

<div class="app" data-theme={theme}>
	<!-- ================= EFEK LATAR PER TEMA ================= -->
	<div class="fx" aria-hidden="true">
		{#key theme}
			<div class="layers" data-fx={theme}>
				<i class="blob b1"></i>
				<i class="blob b2"></i>
				<i class="blob b3"></i>
				{#if theme === 'forest'}
					<div class="rays"></div>
					<div class="mist"></div>
				{/if}
				{#if theme === 'sunset'}
					<div class="sun"></div>
					<svg class="wave w1" viewBox="0 0 1200 120" preserveAspectRatio="none"><path d="M0 60 C100 30 200 90 300 60 C400 30 500 90 600 60 C700 30 800 90 900 60 C1000 30 1100 90 1200 60 V120 H0Z" /></svg>
					<svg class="wave w2" viewBox="0 0 1200 120" preserveAspectRatio="none"><path d="M0 60 C100 30 200 90 300 60 C400 30 500 90 600 60 C700 30 800 90 900 60 C1000 30 1100 90 1200 60 V120 H0Z" /></svg>
				{/if}
			</div>
		{/key}
		<canvas bind:this={fxCanvas}></canvas>
	</div>

	{#if !sb}
		<!-- ================= BELUM ADA KONFIGURASI ================= -->
		<section class="auth-screen">
			<div class="auth-card single">
				<span class="logo">H</span>
				<h1>Harian</h1>
				<p>Konfigurasi Supabase terlebih dahulu.</p>
				<p class="small muted">Tambahkan <code>VITE_SUPABASE_URL</code> dan <code>VITE_SUPABASE_ANON_KEY</code> pada file .env, lalu restart server.</p>
			</div>
		</section>
	{:else if !authReady}
		<!-- ================= MEMERIKSA SESI ================= -->
		<section class="auth-screen">
			<div class="auth-card single">
				<span class="logo pulse">H</span>
				<h1>Harian</h1>
				<p>Memeriksa sesi login…</p>
			</div>
		</section>
	{:else if !user}
		<!-- ================= LOGIN & REGISTER ================= -->
		<section class="auth-screen">
			<div class="auth-shell">
				<!-- panel showcase (desktop) -->
				<div class="auth-hero">
					<div class="brand">
						<span class="logo">H</span>
						<div><b>Harian</b><small>Daily tracking</small></div>
					</div>
					<h2>Catat harimu,<br /><span class="grad">rapikan hidupmu.</span></h2>
					<p class="lead">Keuangan, kegiatan, kebiasaan, dan kesehatan dalam satu dashboard yang tersinkron di semua perangkat.</p>

					<div class="showcase" aria-hidden="true">
						<div class="sc sc1">
							<span class="lbl">Saldo total</span>
							<b>Rp 4.250.000</b>
							<small class="pos">▲ 12% bulan ini</small>
						</div>
						<div class="sc sc2">
							<div class="mring" style="--p:78"><b>78</b></div>
							<div><b>Progres</b><small>hari ini</small></div>
						</div>
						<div class="sc sc3">
							<span class="semo">🔥</span>
							<div><b>12 hari</b><small>beruntun</small></div>
						</div>
					</div>

					<ul class="perks">
						<li>☁️ Sinkron cloud</li>
						<li>🎨 4 tema cantik</li>
						<li>📊 Grafik otomatis</li>
					</ul>
				</div>

				<!-- kartu form -->
				<div class="auth-card">
					<div class="auth-mbrand"><span class="logo">H</span><b>Harian</b></div>

					<div class="auth-tabs" data-mode={authMode} role="tablist" aria-label="Login atau daftar">
						<i class="ind"></i>
						<button type="button" role="tab" aria-selected={authMode === 'login'} class:active={authMode === 'login'} onclick={() => switchAuthMode('login')}>Masuk</button>
						<button type="button" role="tab" aria-selected={authMode === 'register'} class:active={authMode === 'register'} onclick={() => switchAuthMode('register')}>Daftar</button>
					</div>

					{#key authMode}
						<div class="auth-head">
							<h1>{authMode === 'login' ? 'Selamat datang kembali 👋' : 'Mulai perjalananmu ✨'}</h1>
							<p>{authMode === 'login' ? 'Masuk untuk membuka dashboard harianmu.' : 'Buat akun gratis untuk menyimpan semua datamu.'}</p>
						</div>
					{/key}

					{#if authError}<p class="auth-alert error" role="alert">{authError}</p>{/if}
					{#if authMessage}<p class="auth-alert success" role="status">{authMessage}</p>{/if}

					<form class="auth-form" onsubmit={(e) => { e.preventDefault(); authMode === 'login' ? signIn() : signUp(); }}>
						<label>
							<span>Email</span>
							<span class="field">
								<svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="5" width="18" height="14" rx="3" /><path d="m4 7 8 6 8-6" /></svg>
								<input type="email" required autocomplete="email" placeholder="email@contoh.com" bind:value={authEmail} />
							</span>
						</label>

						<label>
							<span>Kata sandi</span>
							<span class="field">
								<svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="4" y="10.5" width="16" height="10" rx="3" /><path d="M8 10.5V8a4 4 0 0 1 8 0v2.5" /></svg>
								<input
									type={showPass ? 'text' : 'password'}
									required
									minlength="6"
									autocomplete={authMode === 'login' ? 'current-password' : 'new-password'}
									placeholder="Minimal 6 karakter"
									bind:value={authPass}
								/>
								<button type="button" class="eye" onclick={() => (showPass = !showPass)} aria-label={showPass ? 'Sembunyikan sandi' : 'Tampilkan sandi'}>
									{#if showPass}
										<svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 3l18 18" /><path d="M10.6 6.2A9.8 9.8 0 0 1 12 6c5 0 8.5 4.2 9.5 6-.4.8-1.3 2-2.6 3.1M6.5 7.6C4.5 9 3.3 10.8 2.5 12c1 1.8 4.5 6 9.5 6 1.5 0 2.8-.4 4-.9" /><path d="M9.9 10a3 3 0 0 0 4.1 4.1" /></svg>
									{:else}
										<svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M2.5 12C3.5 10.2 7 6 12 6s8.5 4.2 9.5 6c-1 1.8-4.5 6-9.5 6s-8.5-4.2-9.5-6z" /><circle cx="12" cy="12" r="3" /></svg>
									{/if}
								</button>
							</span>
						</label>

						<button class="primary auth-submit" type="submit" disabled={authBusy}>
							{#if authBusy}<i class="spin"></i>Memproses…{:else}{authMode === 'login' ? 'Masuk ke dashboard' : 'Buat akun'}<span aria-hidden="true">→</span>{/if}
						</button>
					</form>

					<p class="auth-foot">
						{#if authMode === 'login'}
							Belum punya akun? <button type="button" class="linkbtn" onclick={() => switchAuthMode('register')}>Daftar sekarang</button>
						{:else}
							Sudah punya akun? <button type="button" class="linkbtn" onclick={() => switchAuthMode('login')}>Masuk</button>
						{/if}
					</p>
				</div>
			</div>
		</section>
	{:else}
	<!-- ================= SIDEBAR (desktop) ================= -->
	<aside class="side">
		<div class="brand">
			<span class="logo">H</span>
			<div>
				<b>Harian</b>
				<small>Daily tracking</small>
			</div>
		</div>

		<div class="miniclock" aria-label="Jam sekarang">
			<div><b>{clock}</b><small>{seconds}</small></div>
			<span>{parse(todayKey).toLocaleDateString('id-ID', { weekday: 'long', day: 'numeric', month: 'short' })}</span>
		</div>

		<nav class="sidenav" aria-label="Menu utama">
			{#each navItems as n}
				<button class:active={view === n.id} onclick={() => (view = n.id)}>
					{@render icon(n.icon)}<span>{n.label}</span>
				</button>
			{/each}
		</nav>

		<div class="sidefoot">
			<button class="setbtn" onclick={() => (showSettings = true)}>
				{@render icon('gear')}<span>Pengaturan</span>
			</button>
		</div>
	</aside>

	<!-- ================= KONTEN ================= -->
	<div class="main">
		<!-- header mobile -->
		<div class="mhead">
			<div class="brand">
				<span class="logo">H</span>
				<b>Harian</b>
			</div>
			<div class="mclock"><b>{clock}</b><small>{seconds}</small></div>
		</div>

		<header class="top">
			<div class="ttl">
				<h1>{navItems.find((n) => n.id === view).label}</h1>
				<p>{longDate(selectedDate)}{isToday ? ' · Hari ini' : ''}</p>
			</div>
			<div class="tools">
				<div class="datenav">
					<button class="ib" onclick={() => go(-1)} aria-label="Hari sebelumnya">‹</button>
					<input
						type="date"
						value={selectedDate}
						onchange={(e) => e.currentTarget.value && (selectedDate = e.currentTarget.value)}
						aria-label="Pilih tanggal"
					/>
					<button class="ib" onclick={() => go(1)} aria-label="Hari berikutnya">›</button>
					{#if !isToday}
						<button class="today" onclick={() => (selectedDate = todayKey)}>Hari ini</button>
					{/if}
				</div>
				<button class="syncpill {syncState}" onclick={() => (showSettings = true)} title={syncError || 'Status database'}>
					<i></i>{{ pulling: 'Mengambil…', saving: 'Menyimpan…', idle: 'Tersimpan di cloud', error: 'Gagal sinkron', offline: 'Offline', disabled: 'Database belum aktif' }[syncState]}
				</button>
				<button class="ghost logout" onclick={signOut}>Keluar</button>
				<div class="swatches" role="radiogroup" aria-label="Pilih tema">
					{#each themes as t}
						<button
							class="sw"
							class:on={theme === t.id}
							role="radio"
							aria-checked={theme === t.id}
							aria-label="Tema {t.name}"
							title={t.name}
							style="--sa:{t.a};--sb:{t.b}"
							onclick={() => (settings.theme = t.id)}
						></button>
					{/each}
				</div>
				<button class="ib gearbtn" onclick={() => (showSettings = true)} aria-label="Pengaturan">
					{@render icon('gear')}
				</button>
			</div>
		</header>

		<main>
			<!-- =====================================================
			     RINGKASAN
			===================================================== -->
			{#if view === 'ringkasan'}
				<div class="grid">
					<section class="card hero s8">
						<div class="hero-l">
							<p class="greet">{greeting}{settings.name ? ', ' + settings.name : ''}</p>
							<div class="bigclock"><span>{clock}</span><small>{seconds}</small></div>
							<p class="herodate">{longDate(selectedDate)}{isToday ? ' · Hari ini' : ''}</p>
						</div>
						<div class="hero-r">
							<div class="ring" style="--p:{score}">
								<div class="ring-in"><b>{score}</b><small>progres</small></div>
							</div>
							<p class="scoretxt">{scoreText}</p>
						</div>
					</section>

					<section class="card s4 quick">
						<h3>Catatan cepat <span class="sub">{isToday ? 'hari ini' : longDate(selectedDate)}</span></h3>
						<div class="qrow">
							<span class="qlabel">💧 Air {water}/{waterGoal}</span>
							<div class="stepper">
								<button onclick={() => setH('water', Math.max(0, water - 1))} aria-label="Kurangi gelas">−</button>
								<button onclick={() => setH('water', water + 1)} aria-label="Tambah gelas">+</button>
							</div>
						</div>
						<div class="meter"><i style="width:{Math.min(100, (water / waterGoal) * 100)}%"></i></div>
						<div class="qlabel mt">Suasana hati</div>
						<div class="moods">
							{#each moods as m}
								<button class:on={moodVal === m.v} onclick={() => setH('mood', moodVal === m.v ? 0 : m.v)} title={m.l} aria-label={m.l}>{m.e}</button>
							{/each}
						</div>
						<div class="two mt">
							<label>😴 Tidur (jam)
								<input type="number" min="0" max="24" step="0.5" value={sleepVal} oninput={(e) => setH('sleep', numOrNull(e.currentTarget.value))} />
							</label>
							<label>🏃 Olahraga (menit)
								<input type="number" min="0" value={h.workout ?? ''} oninput={(e) => setH('workout', numOrNull(e.currentTarget.value))} />
							</label>
						</div>
					</section>

					<div class="tiles s12">
						<div class="tile">
							<span class="lbl">Saldo total</span>
							<b class:neg={balance < 0}>{rupiah(balance)}</b>
							<small>Masuk {compact(monthIn)} · Keluar {compact(monthOut)}</small>
						</div>
						<div class="tile">
							<span class="lbl">Pengeluaran {monthLabel}</span>
							<b>{rupiah(monthOut)}</b>
							<small>
								{#if totalBudget}
									{Math.round((monthOut / totalBudget) * 100)}% dari anggaran
								{:else}
									Atur anggaran di Keuangan
								{/if}
							</small>
						</div>
						<div class="tile">
							<span class="lbl">Kegiatan selesai</span>
							<b>{doneCount}<span class="of">/{dayTasksAll.length}</span></b>
							<small>{pendingCount} masih tertunda</small>
						</div>
						<div class="tile">
							<span class="lbl">Kebiasaan tercapai</span>
							<b>{habitsDone}<span class="of">/{habits.length}</span></b>
							<small>{focus[selectedDate]?.min || 0} menit fokus</small>
						</div>
					</div>

					{#if tx.length === 0 && tasks.length === 0}
						<section class="card s12 starter">
							<div>
								<h3>Mulai dengan cepat</h3>
								<p class="muted">Belum ada data. Catat transaksi pertamamu, atau muat data contoh untuk melihat semua grafik terisi.</p>
							</div>
							<div class="btnrow">
								<button class="primary" onclick={seedDemo}>Muat data contoh</button>
								<button class="ghost" onclick={() => (view = 'keuangan')}>Catat transaksi</button>
							</div>
						</section>
					{/if}

					<section class="card s8">
						<h3>Arus kas 14 hari <span class="legend"><i class="d in"></i>Masuk <i class="d out"></i>Keluar</span></h3>
						<div class="chart" bind:clientWidth={cfW}>
							<svg width={cf.W} height={cf.H} viewBox="0 0 {cf.W} {cf.H}" role="img" aria-label="Grafik arus kas 14 hari">
								<defs>
									<linearGradient id="gOut" x1="0" y1="0" x2="0" y2="1">
										<stop offset="0" style="stop-color:var(--neg);stop-opacity:.32" />
										<stop offset="1" style="stop-color:var(--neg);stop-opacity:0" />
									</linearGradient>
									<linearGradient id="gIn" x1="0" y1="0" x2="0" y2="1">
										<stop offset="0" style="stop-color:var(--pos);stop-opacity:.28" />
										<stop offset="1" style="stop-color:var(--pos);stop-opacity:0" />
									</linearGradient>
								</defs>
								{#each cf.grid as g}
									<line class="gl" x1={cf.L} x2={cf.W - 10} y1={g.y} y2={g.y} />
									<text class="ax" x={cf.L - 6} y={g.y + 4} text-anchor="end">{g.label}</text>
								{/each}
								<path d={cf.inc.area} fill="url(#gIn)" />
								<path d={cf.out.area} fill="url(#gOut)" />
								<path class="ln pos" d={cf.inc.d} />
								<path class="ln neg" d={cf.out.d} />
								{#each flow as f, i}
									{#if f.out > 0}<circle class="dt neg" cx={cf.x(i)} cy={cf.out.pts[i][1]} r="3"><title>{f.d}: keluar {rupiah(f.out)}</title></circle>{/if}
									{#if f.in > 0}<circle class="dt pos" cx={cf.x(i)} cy={cf.inc.pts[i][1]} r="3"><title>{f.d}: masuk {rupiah(f.in)}</title></circle>{/if}
									{#if i % 2 === 1 || cf.W > 520}
										<text class="ax" x={cf.x(i)} y={cf.H - 8} text-anchor="middle">{dayNum(f.d)}</text>
									{/if}
								{/each}
							</svg>
						</div>
					</section>

					<section class="card s4">
						<h3>Pengeluaran per kategori <span class="sub">{monthLabel}</span></h3>
						{#if donut.length === 0}
							<p class="empty">Belum ada pengeluaran bulan ini.</p>
						{:else}
							<div class="donutwrap">
								<svg viewBox="0 0 42 42" class="donut" role="img" aria-label="Diagram donat pengeluaran">
									<circle cx="21" cy="21" r="15.9155" class="dtrack" />
									{#each donut as s}
										<circle
											cx="21"
											cy="21"
											r="15.9155"
											class="dseg"
											style="stroke:{s.color}"
											stroke-dasharray="{Math.max(s.frac * 100 - 0.6, 0.1)} {100 - Math.max(s.frac * 100 - 0.6, 0.1)}"
											stroke-dashoffset={-s.off * 100}
										><title>{s.name}: {rupiah(s.val)}</title></circle>
									{/each}
								</svg>
								<div class="dcenter"><b>{compact(monthOut)}</b><small>total</small></div>
							</div>
							<ul class="dlegend">
								{#each donut.slice(0, 5) as s}
									<li><i style="background:{s.color}"></i><span>{s.e} {s.name}</span><b>{Math.round(s.frac * 100)}%</b></li>
								{/each}
							</ul>
						{/if}
					</section>

					<section class="card s8">
						<h3>Konsistensi 26 minggu <span class="sub">{heat.total} aktivitas selesai</span></h3>
						<div class="heat" role="img" aria-label="Peta panas aktivitas 26 minggu">
							{#each heat.cells as c (c.k)}
								<i class="lv{c.lvl}" class:fut={c.future} title="{c.k}: {c.c} aktivitas"></i>
							{/each}
						</div>
						<div class="hleg"><span>Sedikit</span><i class="lv0"></i><i class="lv1"></i><i class="lv2"></i><i class="lv3"></i><i class="lv4"></i><span>Banyak</span></div>
					</section>

					<section class="card s4">
						<h3>Kegiatan {isToday ? 'hari ini' : 'terpilih'} <button class="linkbtn" onclick={() => (view = 'kegiatan')}>Kelola</button></h3>
						{#if dayTasksAll.length === 0}
							<p class="empty">Belum ada kegiatan. Tambahkan di menu Kegiatan.</p>
						{:else}
							<ul class="mini">
								{#each dayTasksAll.slice(0, 5) as t (t.id)}
									<li class:done={t.done}>
										<button class="chk" class:on={t.done} onclick={() => toggleTask(t.id)} aria-label="Tandai selesai">{t.done ? '✓' : ''}</button>
										<span>{t.title}</span>
										<small>{t.time}</small>
									</li>
								{/each}
							</ul>
						{/if}
					</section>
				</div>

				<!-- =====================================================
				     KEUANGAN
				===================================================== -->
			{:else if view === 'keuangan'}
				<div class="grid">
					<div class="tiles s12">
						{#each walletBal as w}
							<div class="tile">
								<span class="lbl">{w.e} {w.n}</span>
								<b class:neg={w.bal < 0}>{rupiah(w.bal)}</b>
								<small>Saldo dompet</small>
							</div>
						{/each}
						<div class="tile accent">
							<span class="lbl">Selisih {monthLabel}</span>
							<b>{rupiah(monthIn - monthOut)}</b>
							<small>Masuk {compact(monthIn)} · Keluar {compact(monthOut)}</small>
						</div>
					</div>

					<section class="card s4">
						<h3>Catat transaksi</h3>
						<form class="form" onsubmit={(e) => { e.preventDefault(); addTx(); }}>
							<div class="seg">
								<button type="button" class:sel={txType === 'out'} onclick={() => setType('out')}>Pengeluaran</button>
								<button type="button" class:sel={txType === 'in'} onclick={() => setType('in')}>Pemasukan</button>
							</div>
							<label>Jumlah (Rp)
								<input type="number" min="0" inputmode="numeric" placeholder="25000" bind:value={txAmount} />
							</label>
							<div class="two">
								<label>Kategori
									<select bind:value={txCat}>{#each cats as c}<option value={c.n}>{c.e} {c.n}</option>{/each}</select>
								</label>
								<label>Dompet
									<select bind:value={txWallet}>{#each wallets as w}<option value={w.n}>{w.e} {w.n}</option>{/each}</select>
								</label>
							</div>
							<label>Catatan
								<input type="text" placeholder="Contoh: makan siang" bind:value={txNote} />
							</label>
							<button class="primary" type="submit">Simpan transaksi</button>
						</form>
					</section>

					<section class="card s8">
						<h3>Pemasukan vs pengeluaran <span class="legend"><i class="d in"></i>Masuk <i class="d out"></i>Keluar</span></h3>
						<div class="chart" bind:clientWidth={mbW}>
							<svg width={mb.W} height={mb.H} viewBox="0 0 {mb.W} {mb.H}" role="img" aria-label="Grafik batang 6 bulan">
								{#each mb.grid as g}
									<line class="gl" x1={mb.L} x2={mb.W - 10} y1={g.y} y2={g.y} />
									<text class="ax" x={mb.L - 6} y={g.y + 4} text-anchor="end">{g.label}</text>
								{/each}
								{#each mb.bars as b}
									<rect class="bar pos" class:cur={b.cur} x={b.xi} y={b.yb - b.hi} width={b.w} height={b.hi} rx="4"><title>{b.label}: masuk {rupiah(b.in)}</title></rect>
									<rect class="bar neg" class:cur={b.cur} x={b.xo} y={b.yb - b.ho} width={b.w} height={b.ho} rx="4"><title>{b.label}: keluar {rupiah(b.out)}</title></rect>
									<text class="ax" class:curtx={b.cur} x={b.x0 + mb.bw / 2} y={mb.H - 8} text-anchor="middle">{b.label}</text>
								{/each}
							</svg>
						</div>
					</section>

					<section class="card s6">
						<h3>Anggaran bulanan <span class="sub">{monthLabel}</span></h3>
						<ul class="budget">
							{#each budgetRows as b}
								<li>
									<div class="btop">
										<span>{b.e} {b.n}</span>
										<span class="bnums">{compact(b.spent)} /
											<input type="number" min="0" placeholder="0" bind:value={budgets[b.n]} aria-label="Anggaran {b.n}" />
										</span>
									</div>
									<div class="meter" class:over={b.limit && b.pct > 100} class:warn={b.limit && b.pct > 80 && b.pct <= 100}>
										<i style="width:{b.limit ? Math.min(100, b.pct) : 0}%"></i>
									</div>
									{#if b.limit && b.pct > 100}<small class="neg">Melebihi anggaran {compact(b.spent - b.limit)}</small>{/if}
								</li>
							{/each}
						</ul>
					</section>

					<section class="card s6">
						<h3>Target tabungan</h3>
						{#if savings.length === 0}
							<p class="empty">Belum ada target. Buat satu di bawah.</p>
						{/if}
						<ul class="goals">
							{#each savings as g (g.id)}
								{@const pct = Math.min(100, Math.round((g.saved / g.target) * 100))}
								<li>
									<div class="gtop">
										<span class="gemo">{g.emoji}</span>
										<div>
											<b>{g.name}</b>
											<small>{rupiah(g.saved)} dari {rupiah(g.target)}</small>
										</div>
										<span class="gpct">{pct}%</span>
										<button class="x" onclick={() => delGoal(g.id)} aria-label="Hapus target">✕</button>
									</div>
									<div class="meter"><i style="width:{pct}%"></i></div>
									<form class="inline" onsubmit={(e) => { e.preventDefault(); addDeposit(g.id); }}>
										<input type="number" placeholder="Nominal tabung" bind:value={deposit[g.id]} />
										<button class="ghost" type="submit">Tabung</button>
									</form>
								</li>
							{/each}
						</ul>
						<form class="inline add" onsubmit={(e) => { e.preventDefault(); addGoal(); }}>
							<input class="emo" type="text" maxlength="2" bind:value={goalEmoji} aria-label="Ikon" />
							<input type="text" placeholder="Nama target" bind:value={goalName} />
							<input type="number" placeholder="Target Rp" bind:value={goalTarget} />
							<button class="primary sm" type="submit">Buat</button>
						</form>
					</section>

					<section class="card s12">
						<h3>
							Riwayat {monthLabel}
							<span class="btnrow">
								<button class="ghost sm" onclick={exportCSV}>Ekspor CSV</button>
							</span>
						</h3>
						<div class="filters">
							<div class="chips">
								{#each [['all', 'Semua'], ['in', 'Masuk'], ['out', 'Keluar']] as f}
									<button class:sel={txFilter === f[0]} onclick={() => (txFilter = f[0])}>{f[1]}</button>
								{/each}
							</div>
							<input class="search" type="search" placeholder="Cari catatan atau kategori" bind:value={txQuery} />
						</div>
						{#if listTx.length === 0}
							<p class="empty">Tidak ada transaksi yang cocok.</p>
						{:else}
							<ul class="list">
								{#each listTx.slice(0, 60) as t (t.id)}
									<li>
										<span class="lemo">{catEmoji(t.type === 'in' ? incomeCats : expenseCats, t.category)}</span>
										<div class="lmain">
											<b>{t.category}</b>
											<small>{t.note || '—'} · {t.wallet || 'Tunai'} · {parse(t.date).toLocaleDateString('id-ID', { day: 'numeric', month: 'short' })}</small>
										</div>
										<span class="amt {t.type === 'in' ? 'pos' : 'neg'}">{t.type === 'in' ? '+' : '−'}{rupiah(t.amount)}</span>
										<button class="x" onclick={() => delTx(t.id)} aria-label="Hapus transaksi">✕</button>
									</li>
								{/each}
							</ul>
							{#if listTx.length > 60}<p class="muted center">Menampilkan 60 transaksi terbaru.</p>{/if}
						{/if}
					</section>
				</div>

				<!-- =====================================================
				     KEGIATAN
				===================================================== -->
			{:else if view === 'kegiatan'}
				<div class="grid">
					<section class="card s4">
						<h3>Tambah kegiatan</h3>
						<form class="form" onsubmit={(e) => { e.preventDefault(); addTask(); }}>
							<label>Kegiatan
								<input type="text" placeholder="Contoh: rapat tim" bind:value={taskTitle} />
							</label>
							<div class="two">
								<label>Jam<input type="time" bind:value={taskTime} /></label>
								<label>Prioritas
									<select bind:value={taskPri}>{#each priorities as p}<option>{p}</option>{/each}</select>
								</label>
							</div>
							<label>Kategori
								<select bind:value={taskCat}>{#each taskCats as c}<option value={c.n}>{c.e} {c.n}</option>{/each}</select>
							</label>
							<button class="primary" type="submit">Tambah kegiatan</button>
						</form>
					</section>

					<section class="card s4 timer">
						<h3>Timer fokus <span class="sub">{focus[selectedDate]?.n || 0} sesi · {focus[selectedDate]?.min || 0} menit</span></h3>
						<div class="chips center">
							<button class:sel={timerMode === 'focus'} onclick={() => setMode('focus')}>Fokus</button>
							<button class:sel={timerMode === 'short'} onclick={() => setMode('short')}>Istirahat 5</button>
							<button class:sel={timerMode === 'long'} onclick={() => setMode('long')}>Istirahat 15</button>
						</div>
						<div class="ring big" style="--p:{timerPct}">
							<div class="ring-in"><b class="tnum">{mmss(timerLeft)}</b><small>{timerMode === 'focus' ? 'fokus' : 'istirahat'}</small></div>
						</div>
						<div class="btnrow center">
							<button class="primary" onclick={toggleTimer}>{running ? 'Jeda' : timerLeft < dur(timerMode) ? 'Lanjut' : 'Mulai'}</button>
							<button class="ghost" onclick={resetTimer}>Ulang</button>
						</div>
					</section>

					<section class="card s4">
						<h3>Progres hari ini</h3>
						<div class="ring" style="--p:{progress}">
							<div class="ring-in"><b>{progress}%</b><small>{doneCount}/{dayTasksAll.length}</small></div>
						</div>
						<h4 class="sh">Kegiatan selesai 7 hari</h4>
						{@render columns(weekTasks, labels7, Math.max(...weekTasks, 1), (v) => v, 6)}
					</section>

					<section class="card s12">
						<h3>
							Daftar kegiatan
							<span class="btnrow"><button class="ghost sm" onclick={carryOver}>Pindahkan yang tertunda ke besok</button></span>
						</h3>
						<div class="chips">
							{#each [['all', 'Semua'], ['active', 'Belum'], ['done', 'Selesai']] as f}
								<button class:sel={taskFilter === f[0]} onclick={() => (taskFilter = f[0])}>{f[1]}</button>
							{/each}
						</div>
						{#if dayTasks.length === 0}
							<p class="empty">Tidak ada kegiatan di daftar ini. Tambahkan satu untuk memulai hari.</p>
						{:else}
							<ul class="list tasks">
								{#each dayTasks as t (t.id)}
									<li class:done={t.done}>
										<button class="chk" class:on={t.done} onclick={() => toggleTask(t.id)} aria-label="Tandai selesai">{t.done ? '✓' : ''}</button>
										<div class="lmain">
											<b>{t.title}</b>
											<small>{catEmoji(taskCats, t.category)} {t.category}{t.time ? ' · ' + t.time : ''}</small>
										</div>
										<span class="pri {(t.pri || 'Sedang').toLowerCase()}">{t.pri || 'Sedang'}</span>
										<button class="x" onclick={() => delTask(t.id)} aria-label="Hapus kegiatan">✕</button>
									</li>
								{/each}
							</ul>
						{/if}
					</section>
				</div>

				<!-- =====================================================
				     KEBIASAAN
				===================================================== -->
			{:else if view === 'kebiasaan'}
				<div class="grid">
					<section class="card s8">
						<h3>Pelacak 7 hari <span class="sub">{habitsDone}/{habits.length} hari ini</span></h3>
						{#if habits.length === 0}
							<p class="empty">Belum ada kebiasaan. Tambahkan satu di samping.</p>
						{:else}
							<div class="hhead">
								<span></span>
								{#each days7 as d}<span class:cur={d === selectedDate}>{shortDay(d)}<br />{dayNum(d)}</span>{/each}
								<span></span>
							</div>
							{#each habits as x (x.id)}
								<div class="hrow">
									<div class="hname">
										<span class="hemo">{x.emoji}</span>
										<div><b>{x.name}</b><small>🔥 {streak(x, todayKey)} hari beruntun</small></div>
									</div>
									{#each days7 as d}
										<button
											class="dot"
											class:on={x.days[d]}
											class:cur={d === selectedDate}
											onclick={() => toggleHabit(x.id, d)}
											aria-label="{x.name} {d}"
											aria-pressed={!!x.days[d]}
										>{x.days[d] ? '✓' : ''}</button>
									{/each}
									<button class="x" onclick={() => delHabit(x.id)} aria-label="Hapus kebiasaan">✕</button>
								</div>
							{/each}
						{/if}
					</section>

					<section class="card s4">
						<h3>Kebiasaan baru</h3>
						<form class="form" onsubmit={(e) => { e.preventDefault(); addHabit(); }}>
							<div class="two emo2">
								<label>Ikon<input type="text" maxlength="2" bind:value={habitEmoji} /></label>
								<label>Nama<input type="text" placeholder="Contoh: tidur sebelum jam 10" bind:value={habitName} /></label>
							</div>
							<button class="primary" type="submit">Tambah kebiasaan</button>
						</form>
					</section>

					<section class="card s12">
						<h3>Pencapaian 30 hari <span class="sub">hingga {longDate(selectedDate)}</span></h3>
						{#if habits.length === 0}
							<p class="empty">Tambahkan kebiasaan untuk melihat statistiknya.</p>
						{:else}
							<ul class="hstat">
								{#each habits as x, i (x.id)}
									<li>
										<span class="hs-name">{x.emoji} {x.name}</span>
										<div class="meter"><i style="width:{habitStats[i].pct}%"></i></div>
										<b>{habitStats[i].pct}%</b>
										<small>{habitStats[i].c}/30 hari</small>
									</li>
								{/each}
							</ul>
						{/if}
					</section>

					<section class="card s12">
						<h3>Konsistensi 26 minggu <span class="sub">{heat.total} aktivitas selesai</span></h3>
						<div class="heat" role="img" aria-label="Peta panas aktivitas">
							{#each heat.cells as c (c.k)}
								<i class="lv{c.lvl}" class:fut={c.future} title="{c.k}: {c.c} aktivitas"></i>
							{/each}
						</div>
					</section>
				</div>

				<!-- =====================================================
				     KESEHATAN
				===================================================== -->
			{:else}
				<div class="grid">
					<section class="card s4">
						<h3>Air minum <span class="sub">{water}/{waterGoal} gelas</span></h3>
						<div class="glasses">
							{#each Array(Math.max(waterGoal, water)) as _, i}
								<button class="glass" class:on={i < water} onclick={() => setH('water', water === i + 1 ? i : i + 1)} aria-label="Gelas {i + 1}">💧</button>
							{/each}
						</div>
						<div class="meter mt"><i style="width:{Math.min(100, (water / waterGoal) * 100)}%"></i></div>
					</section>

					<section class="card s4">
						<h3>Tidur <span class="sub">target {sleepGoal} jam</span></h3>
						<label class="bigin">Durasi tidur (jam)
							<input type="number" min="0" max="24" step="0.5" value={sleepVal} oninput={(e) => setH('sleep', numOrNull(e.currentTarget.value))} />
						</label>
						<div class="meter mt"><i style="width:{Math.min(100, ((h.sleep || 0) / sleepGoal) * 100)}%"></i></div>
					</section>

					<section class="card s4">
						<h3>Suasana hati & tubuh</h3>
						<div class="moods">
							{#each moods as m}
								<button class:on={moodVal === m.v} onclick={() => setH('mood', moodVal === m.v ? 0 : m.v)} title={m.l} aria-label={m.l}>{m.e}</button>
							{/each}
						</div>
						<div class="two mt">
							<label>Olahraga (menit)
								<input type="number" min="0" value={h.workout ?? ''} oninput={(e) => setH('workout', numOrNull(e.currentTarget.value))} />
							</label>
						</div>
					</section>

					<section class="card s6">
						<h3>Tidur 7 hari <span class="sub">jam per malam</span></h3>
						{@render columns(weekSleep, labels7, Math.max(...weekSleep, sleepGoal), (v) => v, 6)}
					</section>

					<section class="card s6">
						<h3>Suasana hati 14 hari</h3>
						<div class="chart" bind:clientWidth={moW}>
							<svg width={mo.W} height={mo.H} viewBox="0 0 {mo.W} {mo.H}" role="img" aria-label="Grafik suasana hati">
								{#each mo.grid as g}
									<line class="gl" x1={mo.L} x2={mo.W - 12} y1={g.y} y2={g.y} />
									<text x={mo.L - 6} y={g.y + 5} text-anchor="end" class="emo-ax">{g.e}</text>
								{/each}
								<path class="ln acc" d={mo.d} />
								{#each mo.pts as p}
									{#if p}<circle class="dt acc" cx={p[0]} cy={p[1]} r="3.5" />{/if}
								{/each}
								{#each days14 as d, i}
									{#if i % 2 === 1 || mo.W > 520}<text class="ax" x={mo.x(i)} y={mo.H - 8} text-anchor="middle">{dayNum(d)}</text>{/if}
								{/each}
							</svg>
						</div>
					</section>

					<section class="card s12">
						<h3>Jurnal harian <span class="sub">{longDate(selectedDate)}</span></h3>
						<textarea
							rows="5"
							placeholder="Apa yang kamu syukuri hari ini? Apa yang ingin diperbaiki besok?"
							value={journal[selectedDate] || ''}
							oninput={(e) => (journal[selectedDate] = e.currentTarget.value)}
						></textarea>
						{#if journalRecent.length}
							<ul class="jlist">
								{#each journalRecent as [d, text]}
									<li>
										<button onclick={() => (selectedDate = d)}>{parse(d).toLocaleDateString('id-ID', { day: 'numeric', month: 'short' })}</button>
										<p>{text.length > 120 ? text.slice(0, 120) + '…' : text}</p>
									</li>
								{/each}
							</ul>
						{/if}
					</section>
				</div>
			{/if}
		</main>
	</div>

	<!-- ================= NAV BAWAH (mobile) ================= -->
	<nav class="bottom" aria-label="Menu utama">
		{#each navItems as n}
			<button class:active={view === n.id} onclick={() => (view = n.id)}>
				{@render icon(n.icon)}<span>{n.label}</span>
			</button>
		{/each}
	</nav>

	<!-- ================= PENGATURAN ================= -->
	{#if showSettings}
		<div class="overlay" role="presentation" onclick={(e) => e.target === e.currentTarget && (showSettings = false)}>
			<div class="modal" role="dialog" aria-modal="true" aria-label="Pengaturan">
				<div class="mtop">
					<h2>Pengaturan</h2>
					<button class="x" onclick={() => (showSettings = false)} aria-label="Tutup">✕</button>
				</div>

				<label>Nama panggilan
					<input type="text" placeholder="Contoh: Andi" bind:value={settings.name} />
				</label>

				<div class="three">
					<label>Target air (gelas)<input type="number" min="1" max="20" bind:value={settings.waterGoal} /></label>
					<label>Target tidur (jam)<input type="number" min="1" max="14" step="0.5" bind:value={settings.sleepGoal} /></label>
					<label>Durasi fokus (menit)<input type="number" min="5" max="90" bind:value={settings.focusMin} onchange={() => !running && (timerLeft = dur(timerMode))} /></label>
				</div>

				<div class="setgroup">
					<span class="lbl">Tema</span>
					<div class="themegrid">
						{#each themes as t}
							<button class="tcard" class:on={theme === t.id} style="--sa:{t.a};--sb:{t.b}" onclick={() => (settings.theme = t.id)}>
								<i></i>{t.name}
							</button>
						{/each}
					</div>
				</div>

				<div class="setgroup">
					<span class="lbl">Akun & database</span>
					<p class="small">Login sebagai <b>{user?.email}</b></p>
					{#if syncError}<p class="small neg">Error: {syncError}</p>{/if}
					<div class="btnrow wrap">
						<button class="ghost" onclick={pushAll}>Simpan sekarang</button>
						<button class="ghost" onclick={pullAll}>Muat ulang dari database</button>
						<button class="ghost danger" onclick={signOut}>Keluar</button>
					</div>
				</div>

				<div class="setgroup">
					<span class="lbl">Data</span>
					<div class="btnrow wrap">
						<button class="ghost" onclick={backup}>Unduh cadangan</button>
						<label class="ghost filebtn">Pulihkan cadangan<input type="file" accept="application/json" onchange={restore} /></label>
						<button class="ghost" onclick={seedDemo}>Muat data contoh</button>
						<button class="ghost danger" onclick={resetAll}>Hapus semua</button>
					</div>
					<p class="muted small">Data tersimpan otomatis di database akunmu. Unduh cadangan secara berkala agar lebih aman.</p>
				</div>
			</div>
		</div>
	{/if}

	{#if toast}<div class="toast" role="status">{toast}</div>{/if}
{/if}
</div>

<style>
	:global(html),
	:global(body) {
		margin: 0 !important;
		padding: 0 !important;
	}
	:global(body) {
		display: block !important;
		place-items: initial !important;
		min-width: 0 !important;
		text-align: left !important;
	}
	:global(#app) {
		width: 100% !important;
		max-width: none !important;
		margin: 0 !important;
		padding: 0 !important;
		text-align: left !important;
	}
	:global(*),
	:global(*::before),
	:global(*::after) {
		box-sizing: border-box;
	}

	/* ===== TOKEN TEMA ===== */
	.app {
		--bg: #0a1020;
		--bg2: #111d3a;
		--surface: rgba(255, 255, 255, 0.05);
		--surface2: rgba(255, 255, 255, 0.08);
		--line: rgba(255, 255, 255, 0.1);
		--side: rgba(255, 255, 255, 0.03);
		--text: #e9f0ff;
		--muted: #8fa0c4;
		--accent: #5eead4;
		--accent2: #7aa7ff;
		--on-accent: #05211e;
		--pos: #5fe3a1;
		--neg: #ff8ba0;
		--warn: #ffcf70;
		--glow: rgba(94, 234, 212, 0.14);
		--shadow: 0 10px 30px rgba(0, 0, 0, 0.22);
		--c1: #5eead4;
		--c2: #7aa7ff;
		--c3: #c4a1ff;
		--c4: #ffb36b;
		--c5: #ff8ba0;
		--c6: #a6e36f;
	}
	.app[data-theme='sakura'] {
		--bg: #fff4f6;
		--bg2: #ffe2ea;
		--surface: rgba(255, 255, 255, 0.88);
		--surface2: rgba(232, 83, 122, 0.08);
		--line: rgba(120, 30, 60, 0.12);
		--side: rgba(255, 255, 255, 0.6);
		--text: #44182a;
		--muted: #98677a;
		--accent: #e8537a;
		--accent2: #b455d9;
		--on-accent: #ffffff;
		--pos: #1f9d68;
		--neg: #d6336c;
		--warn: #c47a00;
		--glow: rgba(232, 83, 122, 0.16);
		--shadow: 0 8px 24px rgba(200, 60, 100, 0.1);
		--c1: #e8537a;
		--c2: #b455d9;
		--c3: #5b8def;
		--c4: #f59f3a;
		--c5: #2bb3a3;
		--c6: #8b6bd6;
	}
	.app[data-theme='forest'] {
		--bg: #0e2219;
		--bg2: #17382a;
		--surface: rgba(255, 255, 255, 0.055);
		--surface2: rgba(217, 242, 122, 0.09);
		--line: rgba(217, 242, 122, 0.14);
		--side: rgba(0, 0, 0, 0.14);
		--text: #edf6e4;
		--muted: #96b39d;
		--accent: #d9f27a;
		--accent2: #7fd1a0;
		--on-accent: #1b2a08;
		--pos: #a7f3a0;
		--neg: #ffb199;
		--warn: #ffd77a;
		--glow: rgba(217, 242, 122, 0.12);
		--c1: #d9f27a;
		--c2: #7fd1a0;
		--c3: #6cc3e0;
		--c4: #ffb86b;
		--c5: #ff9a8b;
		--c6: #c8a2ff;
	}
	.app[data-theme='sunset'] {
		--bg: #25102d;
		--bg2: #46193f;
		--surface: rgba(255, 255, 255, 0.07);
		--surface2: rgba(255, 179, 107, 0.1);
		--line: rgba(255, 179, 107, 0.18);
		--side: rgba(0, 0, 0, 0.16);
		--text: #fff1e6;
		--muted: #d1a8b8;
		--accent: #ffb36b;
		--accent2: #ff7f9e;
		--on-accent: #3a1a05;
		--pos: #8be0b0;
		--neg: #ff8c9d;
		--warn: #ffd98a;
		--glow: rgba(255, 140, 90, 0.18);
		--c1: #ffb36b;
		--c2: #ff7f9e;
		--c3: #c79bff;
		--c4: #7fd1e8;
		--c5: #ffd98a;
		--c6: #8be0b0;
	}

	.app {
		min-height: 100vh;
		min-height: 100dvh;
		display: grid;
		width: 100%;
		text-align: left;
		grid-template-columns: 260px minmax(0, 1fr);
		color: var(--text);
		font-family: 'DM Sans', system-ui, -apple-system, 'Segoe UI', sans-serif;
		font-size: 15px;
		line-height: 1.45;
		background:
			radial-gradient(900px 520px at 90% -8%, var(--glow), transparent 60%),
			radial-gradient(700px 500px at 20% 110%, var(--glow), transparent 60%),
			linear-gradient(160deg, var(--bg), var(--bg2));
		background-attachment: fixed;
		transition: color 0.3s;
	}
	h1,
	h2,
	h3,
	h4 {
		font-family: 'Bricolage Grotesque', 'DM Sans', sans-serif;
		margin: 0;
	}
	button,
	input,
	select,
	textarea {
		font: inherit;
		color: inherit;
	}
	button {
		cursor: pointer;
	}
	button:focus-visible,
	input:focus-visible,
	select:focus-visible,
	textarea:focus-visible {
		outline: 2px solid var(--accent);
		outline-offset: 2px;
	}
	.muted {
		color: var(--muted);
	}
	.small {
		font-size: 0.82rem;
	}
	.center {
		text-align: center;
		justify-content: center;
	}
	.pos {
		color: var(--pos);
	}
	.neg {
		color: var(--neg);
	}
	.mt {
		margin-top: 12px;
	}

	/* =====================================================
	   EFEK LATAR PER TEMA
	===================================================== */
	.fx {
		position: fixed;
		inset: 0;
		z-index: 0;
		pointer-events: none;
		overflow: hidden;
	}
	.fx canvas {
		position: absolute;
		inset: 0;
	}
	.layers {
		position: absolute;
		inset: 0;
		animation: fxin 1.2s ease both;
	}
	@keyframes fxin {
		from { opacity: 0; }
		to { opacity: 1; }
	}
	.blob {
		position: absolute;
		border-radius: 50%;
		filter: blur(90px);
		will-change: transform;
	}
	.b1 { width: 52vw; height: 42vh; left: -8vw; top: -10vh; animation: drift1 22s ease-in-out infinite alternate; }
	.b2 { width: 46vw; height: 40vh; right: -10vw; top: 4vh; animation: drift2 26s ease-in-out infinite alternate; }
	.b3 { width: 40vw; height: 36vh; left: 28vw; bottom: -14vh; animation: drift1 30s ease-in-out infinite alternate-reverse; }
	@keyframes drift1 {
		from { transform: translate(0, 0) scale(1); }
		to { transform: translate(9vw, 6vh) scale(1.2); }
	}
	@keyframes drift2 {
		from { transform: translate(0, 0) scale(1.1); }
		to { transform: translate(-10vw, 8vh) scale(0.9); }
	}
	[data-fx='midnight'] .b1 { background: rgba(45, 212, 191, 0.34); }
	[data-fx='midnight'] .b2 { background: rgba(122, 120, 255, 0.34); }
	[data-fx='midnight'] .b3 { background: rgba(60, 220, 150, 0.2); }
	[data-fx='sakura'] .b1 { background: rgba(255, 150, 185, 0.5); }
	[data-fx='sakura'] .b2 { background: rgba(200, 160, 255, 0.4); }
	[data-fx='sakura'] .b3 { background: rgba(255, 200, 170, 0.45); }
	[data-fx='forest'] .b1 { background: rgba(120, 200, 110, 0.2); }
	[data-fx='forest'] .b2 { background: rgba(217, 242, 122, 0.12); }
	[data-fx='forest'] .b3 { background: rgba(60, 170, 130, 0.22); }
	[data-fx='sunset'] .b1 { background: rgba(255, 110, 140, 0.28); }
	[data-fx='sunset'] .b2 { background: rgba(160, 90, 255, 0.26); }
	[data-fx='sunset'] .b3 { background: rgba(255, 170, 90, 0.3); }

	/* forest: sinar & kabut */
	.rays {
		position: absolute;
		inset: -20% -10% 30% -10%;
		background: repeating-linear-gradient(105deg, transparent 0 7%, rgba(230, 255, 160, 0.09) 9%, transparent 13% 20%);
		mask-image: linear-gradient(to bottom, #000 0%, transparent 85%);
		-webkit-mask-image: linear-gradient(to bottom, #000 0%, transparent 85%);
		transform-origin: top left;
		animation: sway 14s ease-in-out infinite alternate;
	}
	@keyframes sway {
		from { transform: rotate(-2deg); opacity: 0.55; }
		to { transform: rotate(2.5deg); opacity: 1; }
	}
	.mist {
		position: absolute;
		left: -10%;
		right: -10%;
		bottom: 0;
		height: 38vh;
		background:
			radial-gradient(60% 100% at 20% 100%, rgba(190, 235, 200, 0.16), transparent 70%),
			radial-gradient(55% 90% at 80% 100%, rgba(190, 235, 200, 0.12), transparent 70%);
		animation: mist 18s ease-in-out infinite alternate;
	}
	@keyframes mist {
		from { transform: translateX(-4%); }
		to { transform: translateX(4%); }
	}

	/* sunset: matahari & ombak */
	.sun {
		position: absolute;
		left: 50%;
		bottom: -22vh;
		width: min(70vw, 760px);
		aspect-ratio: 1;
		transform: translateX(-50%);
		border-radius: 50%;
		background: radial-gradient(circle, #ffd98a 0%, #ffb36b 28%, rgba(255, 127, 158, 0.55) 52%, transparent 70%);
		filter: blur(6px);
		opacity: 0.55;
		animation: sunpulse 9s ease-in-out infinite alternate;
	}
	@keyframes sunpulse {
		from { transform: translateX(-50%) scale(1); opacity: 0.45; }
		to { transform: translateX(-50%) scale(1.07); opacity: 0.65; }
	}
	.wave {
		position: absolute;
		left: 0;
		bottom: 0;
		width: 200%;
		height: 18vh;
		min-height: 90px;
	}
	.wave path { fill: currentColor; }
	.w1 { color: rgba(255, 140, 120, 0.16); animation: wave 26s linear infinite; }
	.w2 { color: rgba(120, 50, 140, 0.32); height: 13vh; animation: wave 18s linear infinite reverse; }
	@keyframes wave {
		from { transform: translateX(0); }
		to { transform: translateX(-50%); }
	}

	/* kaca & sentuhan khas per tema */
	.card,
	.tile,
	.miniclock {
		backdrop-filter: blur(14px) saturate(1.25);
		-webkit-backdrop-filter: blur(14px) saturate(1.25);
		transition: border-color 0.3s, box-shadow 0.3s;
	}
	.ring { box-shadow: 0 0 34px var(--glow); }
	.logo { box-shadow: 0 6px 22px var(--glow); }
	.ttl h1 {
		background: linear-gradient(90deg, var(--text), var(--accent));
		-webkit-background-clip: text;
		background-clip: text;
		color: transparent;
	}
	.app[data-theme='midnight'] .card:hover {
		border-color: rgba(94, 234, 212, 0.45);
		box-shadow: 0 0 0 1px rgba(94, 234, 212, 0.18), 0 12px 40px rgba(94, 234, 212, 0.12);
	}
	.app[data-theme='sakura'] .card:hover {
		border-color: rgba(232, 83, 122, 0.4);
		box-shadow: 0 14px 40px rgba(232, 83, 122, 0.18);
	}
	.app[data-theme='sakura'] .ttl h1 {
		background: linear-gradient(90deg, #44182a, #e8537a 60%, #b455d9);
		-webkit-background-clip: text;
		background-clip: text;
	}
	.app[data-theme='forest'] .card:hover {
		border-color: rgba(217, 242, 122, 0.4);
		box-shadow: 0 0 36px rgba(217, 242, 122, 0.1);
	}
	.hero {
		position: relative;
		overflow: hidden;
	}
	.app[data-theme='forest'] .hero::after {
		content: '';
		position: absolute;
		inset: 0;
		border-radius: inherit;
		pointer-events: none;
		background: linear-gradient(110deg, transparent 40%, rgba(217, 242, 122, 0.1) 50%, transparent 60%);
		background-size: 250% 100%;
		animation: shine 7s ease-in-out infinite;
	}
	@keyframes shine {
		from { background-position: 150% 0; }
		to { background-position: -50% 0; }
	}
	.app[data-theme='sunset'] .hero {
		background:
			linear-gradient(120deg, rgba(255, 179, 107, 0.3), rgba(255, 127, 158, 0.22), rgba(160, 90, 255, 0.22), rgba(255, 179, 107, 0.3)),
			var(--surface);
		background-size: 300% 100%;
		animation: sunflow 14s ease-in-out infinite alternate;
	}
	@keyframes sunflow {
		from { background-position: 0 0; }
		to { background-position: 100% 0; }
	}
	.app[data-theme='sunset'] .card:hover {
		border-color: rgba(255, 179, 107, 0.5);
		box-shadow: 0 14px 40px rgba(255, 127, 158, 0.18);
	}

	/* ===== SIDEBAR ===== */
	.side {
		position: sticky;
		top: 0;
		z-index: 3;
		height: 100vh;
		height: 100dvh;
		padding: 22px 16px;
		display: flex;
		flex-direction: column;
		gap: 20px;
		background: var(--side);
		border-right: 1px solid var(--line);
		backdrop-filter: blur(12px);
	}
	.brand {
		display: flex;
		align-items: center;
		gap: 11px;
	}
	.brand b {
		font-family: 'Bricolage Grotesque', sans-serif;
		font-size: 1.15rem;
		display: block;
		line-height: 1.1;
	}
	.brand small {
		color: var(--muted);
		font-size: 0.74rem;
	}
	.logo {
		width: 38px;
		height: 38px;
		border-radius: 12px 12px 12px 4px;
		display: grid;
		place-items: center;
		font-family: 'Bricolage Grotesque', sans-serif;
		font-weight: 800;
		font-size: 1.2rem;
		color: var(--on-accent);
		background: linear-gradient(135deg, var(--accent), var(--accent2));
	}
	.miniclock {
		padding: 14px;
		border-radius: 16px;
		background: var(--surface);
		border: 1px solid var(--line);
	}
	.miniclock div {
		display: flex;
		align-items: baseline;
		gap: 6px;
	}
	.miniclock b {
		font-family: 'Bricolage Grotesque', sans-serif;
		font-size: 2rem;
		font-weight: 800;
		letter-spacing: -0.02em;
		font-variant-numeric: tabular-nums;
	}
	.miniclock small {
		color: var(--accent);
		font-weight: 700;
		font-variant-numeric: tabular-nums;
	}
	.miniclock span {
		color: var(--muted);
		font-size: 0.82rem;
	}
	.sidenav {
		display: grid;
		gap: 4px;
	}
	.sidenav button,
	.setbtn {
		display: flex;
		align-items: center;
		gap: 12px;
		width: 100%;
		padding: 11px 12px;
		border: 0;
		border-radius: 12px;
		background: transparent;
		color: var(--muted);
		font-weight: 500;
		text-align: left;
		transition: background 0.15s, color 0.15s;
	}
	.sidenav button:hover,
	.setbtn:hover {
		background: var(--surface);
		color: var(--text);
	}
	.sidenav button.active {
		background: var(--accent);
		color: var(--on-accent);
		font-weight: 700;
	}
	.sidefoot {
		margin-top: auto;
	}

	/* ===== MAIN ===== */
	.main {
		position: relative;
		z-index: 2;
		min-width: 0;
		padding: 24px clamp(14px, 3vw, 36px) 48px;
	}
	.mhead {
		display: none;
	}
	.main > .mhead,
	.main > .top,
	.main > main {
		width: 100%;
		max-width: 1680px;
		margin-left: auto;
		margin-right: auto;
	}
	.top {
		display: flex;
		justify-content: space-between;
		align-items: flex-end;
		gap: 16px;
		flex-wrap: wrap;
		margin-bottom: 20px;
	}
	.ttl h1 {
		font-size: clamp(1.6rem, 4vw, 2.2rem);
		letter-spacing: -0.02em;
		line-height: 1.1;
	}
	.ttl p {
		margin: 4px 0 0;
		color: var(--muted);
	}
	.tools {
		display: flex;
		align-items: center;
		gap: 10px;
		flex-wrap: wrap;
	}
	.datenav {
		display: flex;
		align-items: center;
		gap: 6px;
	}
	.ib {
		width: 38px;
		height: 38px;
		display: grid;
		place-items: center;
		border-radius: 12px;
		border: 1px solid var(--line);
		background: var(--surface);
		font-size: 1.25rem;
		line-height: 1;
	}
	.ib:hover {
		background: var(--surface2);
	}
	.datenav input {
		height: 38px;
		padding: 0 10px;
		border-radius: 12px;
		border: 1px solid var(--line);
		background: var(--surface);
		color-scheme: dark;
	}
	.app[data-theme='sakura'] .datenav input {
		color-scheme: light;
	}
	.today {
		height: 38px;
		padding: 0 12px;
		border-radius: 12px;
		border: 1px solid var(--accent);
		background: transparent;
		color: var(--accent);
		font-weight: 700;
	}
	.swatches {
		display: flex;
		gap: 6px;
		padding: 5px;
		border-radius: 999px;
		border: 1px solid var(--line);
		background: var(--surface);
	}
	.sw {
		width: 26px;
		height: 26px;
		border-radius: 50%;
		border: 2px solid transparent;
		background: linear-gradient(135deg, var(--sb) 50%, var(--sa) 50%);
		box-shadow: inset 0 0 0 1px rgba(128, 128, 128, 0.4);
		padding: 0;
	}
	.sw.on {
		border-color: var(--text);
	}
	.gearbtn {
		display: none;
	}

	/* ===== GRID ===== */
	.grid {
		display: grid;
		grid-template-columns: repeat(12, minmax(0, 1fr));
		gap: 14px;
	}
	.s4 { grid-column: span 4; }
	.s6 { grid-column: span 6; }
	.s8 { grid-column: span 8; }
	.s12 { grid-column: span 12; }
	.card {
		background: var(--surface);
		border: 1px solid var(--line);
		border-radius: 20px;
		padding: 18px 18px 20px;
		box-shadow: var(--shadow);
		min-width: 0;
	}
	.card h3 {
		display: flex;
		justify-content: space-between;
		align-items: center;
		gap: 10px;
		flex-wrap: wrap;
		font-size: 1.02rem;
		margin-bottom: 14px;
	}
	.sub {
		font-family: 'DM Sans', sans-serif;
		font-weight: 400;
		font-size: 0.8rem;
		color: var(--muted);
	}
	.sh {
		font-size: 0.85rem;
		color: var(--muted);
		font-weight: 500;
		margin: 16px 0 8px;
	}
	.empty {
		margin: 0;
		color: var(--muted);
		font-size: 0.92rem;
	}
	.linkbtn {
		background: none;
		border: 0;
		color: var(--accent);
		font: 700 0.82rem 'DM Sans', sans-serif;
		text-decoration: underline;
		text-underline-offset: 3px;
		padding: 0;
	}

	/* ===== HERO ===== */
	.hero {
		display: grid;
		grid-template-columns: minmax(0, 1fr) auto;
		align-items: center;
		gap: 24px;
		background:
			linear-gradient(120deg, color-mix(in srgb, var(--accent) 24%, transparent), transparent 62%),
			var(--surface);
		padding: 24px;
		border-radius: 26px;
	}
	.greet {
		margin: 0;
		color: var(--muted);
		font-weight: 500;
	}
	.bigclock {
		display: flex;
		align-items: flex-start;
		gap: 8px;
		font-family: 'Bricolage Grotesque', sans-serif;
		font-weight: 800;
		font-size: clamp(3.2rem, 9vw, 5.4rem);
		line-height: 1;
		letter-spacing: -0.035em;
		font-variant-numeric: tabular-nums;
	}
	.bigclock small {
		font-size: 0.3em;
		color: var(--accent);
		margin-top: 0.4em;
		min-width: 1.6em;
	}
	.herodate {
		margin: 6px 0 0;
		color: var(--muted);
	}
	.hero-r {
		display: grid;
		justify-items: center;
		gap: 8px;
		text-align: center;
		max-width: 200px;
	}
	.hero .ring {
		width: 150px;
		height: 150px;
	}
	.scoretxt {
		margin: 0;
		font-size: 0.8rem;
		color: var(--muted);
	}

	/* ===== RING ===== */
	.ring {
		width: 120px;
		height: 120px;
		border-radius: 50%;
		background: conic-gradient(var(--accent) calc(var(--p) * 1%), var(--surface2) 0);
		display: grid;
		place-items: center;
		margin: 4px auto;
		transition: background 0.4s;
	}
	.ring.big {
		width: 168px;
		height: 168px;
		margin: 14px auto;
	}
	.ring-in {
		width: calc(100% - 22px);
		height: calc(100% - 22px);
		border-radius: 50%;
		background: var(--bg);
		display: grid;
		place-content: center;
		text-align: center;
	}
	.ring-in b {
		font-family: 'Bricolage Grotesque', sans-serif;
		font-size: 1.9rem;
		line-height: 1;
	}
	.ring.big .ring-in b {
		font-size: 2.2rem;
	}
	.ring-in small {
		color: var(--muted);
		font-size: 0.75rem;
	}
	.tnum {
		font-variant-numeric: tabular-nums;
	}

	/* ===== TILES ===== */
	.tiles {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
		gap: 14px;
	}
	.tile {
		padding: 16px 18px;
		border-radius: 18px;
		background: var(--surface);
		border: 1px solid var(--line);
		display: grid;
		gap: 4px;
		min-width: 0;
	}
	.tile.accent {
		background: color-mix(in srgb, var(--accent) 16%, var(--surface));
		border-color: color-mix(in srgb, var(--accent) 40%, transparent);
	}
	.tile .lbl {
		font-size: 0.8rem;
		color: var(--muted);
	}
	.tile b {
		font-family: 'Bricolage Grotesque', sans-serif;
		font-size: clamp(1.25rem, 2.4vw, 1.65rem);
		letter-spacing: -0.02em;
		overflow-wrap: anywhere;
	}
	.tile small {
		color: var(--muted);
		font-size: 0.78rem;
	}
	.of {
		color: var(--muted);
		font-size: 0.65em;
		font-weight: 500;
	}

	/* ===== QUICK ===== */
	.qrow {
		display: flex;
		justify-content: space-between;
		align-items: center;
		margin-bottom: 8px;
	}
	.qlabel {
		font-size: 0.9rem;
		font-weight: 500;
	}
	.stepper {
		display: flex;
		gap: 6px;
	}
	.stepper button {
		width: 32px;
		height: 32px;
		border-radius: 10px;
		border: 1px solid var(--line);
		background: var(--surface2);
		font-size: 1.1rem;
		line-height: 1;
	}
	.moods {
		display: flex;
		gap: 6px;
		margin-top: 8px;
	}
	.moods button {
		flex: 1;
		padding: 8px 0;
		font-size: 1.4rem;
		border-radius: 12px;
		border: 1px solid var(--line);
		background: var(--surface2);
		filter: grayscale(0.7);
		opacity: 0.75;
		transition: transform 0.12s, filter 0.12s;
	}
	.moods button.on {
		filter: none;
		opacity: 1;
		border-color: var(--accent);
		transform: translateY(-2px);
	}

	/* ===== METER ===== */
	.meter {
		height: 8px;
		border-radius: 99px;
		background: var(--surface2);
		overflow: hidden;
	}
	.meter i {
		display: block;
		height: 100%;
		border-radius: 99px;
		background: var(--accent);
		transition: width 0.4s;
	}
	.meter.warn i {
		background: var(--warn);
	}
	.meter.over i {
		background: var(--neg);
	}

	/* ===== CHART ===== */
	.chart {
		width: 100%;
		overflow: hidden;
	}
	.chart svg {
		display: block;
	}
	.gl {
		stroke: var(--line);
		stroke-width: 1;
		stroke-dasharray: 3 4;
	}
	.ax {
		fill: var(--muted);
		font-size: 11px;
		font-family: 'DM Sans', sans-serif;
	}
	.ax.curtx {
		fill: var(--accent);
		font-weight: 700;
	}
	.emo-ax {
		font-size: 13px;
	}
	.ln {
		fill: none;
		stroke-width: 2.4;
		stroke-linecap: round;
		stroke-linejoin: round;
	}
	.ln.pos {
		stroke: var(--pos);
	}
	.ln.neg {
		stroke: var(--neg);
	}
	.ln.acc {
		stroke: var(--accent);
	}
	.dt {
		stroke: var(--bg);
		stroke-width: 1.5;
	}
	.dt.pos {
		fill: var(--pos);
	}
	.dt.neg {
		fill: var(--neg);
	}
	.dt.acc {
		fill: var(--accent);
	}
	.bar {
		opacity: 0.55;
	}
	.bar.cur {
		opacity: 1;
	}
	.bar.pos {
		fill: var(--pos);
	}
	.bar.neg {
		fill: var(--neg);
	}
	.legend {
		font: 400 0.8rem 'DM Sans', sans-serif;
		color: var(--muted);
		display: inline-flex;
		align-items: center;
		gap: 6px;
	}
	.legend .d {
		width: 9px;
		height: 9px;
		border-radius: 50%;
		display: inline-block;
		margin-left: 6px;
	}
	.legend .d.in {
		background: var(--pos);
	}
	.legend .d.out {
		background: var(--neg);
	}

	/* donut */
	.donutwrap {
		position: relative;
		width: min(190px, 100%);
		margin: 0 auto 12px;
	}
	.donut {
		display: block;
		width: 100%;
		transform: rotate(-90deg);
	}
	.dtrack {
		fill: none;
		stroke: var(--surface2);
		stroke-width: 5.5;
	}
	.dseg {
		fill: none;
		stroke-width: 5.5;
	}
	.dcenter {
		position: absolute;
		inset: 0;
		display: grid;
		place-content: center;
		text-align: center;
	}
	.dcenter b {
		font-family: 'Bricolage Grotesque', sans-serif;
		font-size: 1.3rem;
	}
	.dcenter small {
		color: var(--muted);
		font-size: 0.72rem;
	}
	.dlegend {
		list-style: none;
		margin: 0;
		padding: 0;
		display: grid;
		gap: 6px;
		font-size: 0.86rem;
	}
	.dlegend li {
		display: grid;
		grid-template-columns: 10px 1fr auto;
		gap: 8px;
		align-items: center;
	}
	.dlegend i {
		width: 10px;
		height: 10px;
		border-radius: 3px;
	}

	/* kolom mini */
	.cols {
		display: grid;
		grid-template-columns: repeat(var(--n), 1fr);
		gap: 8px;
		height: 160px;
	}
	.col {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 4px;
		min-width: 0;
	}
	.cv {
		font-size: 0.72rem;
		color: var(--muted);
		height: 14px;
	}
	.ct {
		flex: 1;
		width: 100%;
		display: flex;
		align-items: flex-end;
		background: var(--surface2);
		border-radius: 10px;
		overflow: hidden;
	}
	.cb {
		width: 100%;
		background: var(--accent);
		opacity: 0.55;
		border-radius: 8px 8px 0 0;
		transition: height 0.4s;
	}
	.col.cur .cb {
		opacity: 1;
	}
	.cl {
		font-size: 0.74rem;
		color: var(--muted);
	}
	.col.cur .cl {
		color: var(--accent);
		font-weight: 700;
	}

	/* heatmap */
	.heat {
		display: grid;
		grid-template-columns: repeat(26, minmax(0, 1fr));
		grid-template-rows: repeat(7, auto);
		grid-auto-flow: column;
		gap: 3px;
	}
	.heat i,
	.hleg i {
		aspect-ratio: 1;
		border-radius: 4px;
		background: var(--surface2);
		display: block;
	}
	.heat i.fut {
		opacity: 0.25;
	}
	.lv1 { background: color-mix(in srgb, var(--accent) 28%, transparent) !important; }
	.lv2 { background: color-mix(in srgb, var(--accent) 52%, transparent) !important; }
	.lv3 { background: color-mix(in srgb, var(--accent) 76%, transparent) !important; }
	.lv4 { background: var(--accent) !important; }
	.hleg {
		display: flex;
		align-items: center;
		gap: 4px;
		justify-content: flex-end;
		margin-top: 10px;
		font-size: 0.74rem;
		color: var(--muted);
	}
	.hleg i {
		width: 12px;
		height: 12px;
	}
	.hleg span {
		margin: 0 4px;
	}

	/* ===== FORM ===== */
	.form {
		display: grid;
		gap: 12px;
	}
	label {
		display: grid;
		gap: 5px;
		font-size: 0.8rem;
		color: var(--muted);
	}
	input[type='text'],
	input[type='number'],
	input[type='time'],
	input[type='search'],
	select,
	textarea {
		width: 100%;
		padding: 10px 12px;
		border-radius: 12px;
		border: 1px solid var(--line);
		background: var(--surface2);
		color: var(--text);
		color-scheme: dark;
	}
	.app[data-theme='sakura'] input,
	.app[data-theme='sakura'] select,
	.app[data-theme='sakura'] textarea {
		color-scheme: light;
	}
	select option {
		color: #111;
		background: #fff;
	}
	textarea {
		resize: vertical;
		min-height: 110px;
		line-height: 1.5;
	}
	.two {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 10px;
	}
	.two.emo2 {
		grid-template-columns: 70px 1fr;
	}
	.three {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 10px;
		margin-top: 12px;
	}
	.seg {
		display: grid;
		grid-template-columns: 1fr 1fr;
		padding: 4px;
		border-radius: 12px;
		background: var(--surface2);
		border: 1px solid var(--line);
	}
	.seg button {
		border: 0;
		background: transparent;
		padding: 9px;
		border-radius: 9px;
		color: var(--muted);
	}
	.seg button.sel {
		background: var(--accent);
		color: var(--on-accent);
		font-weight: 700;
	}
	.primary {
		padding: 11px 16px;
		border: 0;
		border-radius: 12px;
		background: var(--accent);
		color: var(--on-accent);
		font-weight: 700;
		transition: transform 0.1s, filter 0.15s;
	}
	.primary:hover {
		filter: brightness(1.06);
	}
	.primary:active {
		transform: scale(0.98);
	}
	.ghost {
		padding: 10px 14px;
		border-radius: 12px;
		border: 1px solid var(--line);
		background: var(--surface);
		font-weight: 500;
	}
	.ghost:hover {
		background: var(--surface2);
	}
	.ghost.danger {
		color: var(--neg);
		border-color: color-mix(in srgb, var(--neg) 40%, transparent);
	}
	.sm {
		padding: 7px 12px;
		font-size: 0.82rem;
	}
	.btnrow {
		display: flex;
		gap: 8px;
		align-items: center;
	}
	.btnrow.wrap {
		flex-wrap: wrap;
	}
	.btnrow.center {
		justify-content: center;
	}
	.inline {
		display: flex;
		gap: 8px;
		margin-top: 10px;
	}
	.inline.add {
		margin-top: 16px;
		padding-top: 14px;
		border-top: 1px solid var(--line);
	}
	.inline input.emo {
		width: 54px;
		flex: none;
		text-align: center;
	}
	.chips {
		display: flex;
		gap: 6px;
		flex-wrap: wrap;
		margin-bottom: 12px;
	}
	.chips button {
		padding: 6px 13px;
		border-radius: 99px;
		border: 1px solid var(--line);
		background: transparent;
		color: var(--muted);
		font-size: 0.85rem;
	}
	.chips button.sel {
		background: var(--accent);
		border-color: var(--accent);
		color: var(--on-accent);
		font-weight: 700;
	}
	.filters {
		display: flex;
		gap: 10px;
		justify-content: space-between;
		flex-wrap: wrap;
		align-items: flex-start;
	}
	.search {
		max-width: 280px;
	}
	.filebtn {
		cursor: pointer;
		display: inline-block;
		color: var(--text);
	}
	.filebtn input {
		display: none;
	}

	/* ===== LIST ===== */
	.list {
		list-style: none;
		margin: 0;
		padding: 0;
	}
	.list li {
		display: flex;
		align-items: center;
		gap: 12px;
		padding: 11px 0;
		border-bottom: 1px solid var(--line);
	}
	.list li:last-child {
		border-bottom: 0;
	}
	.lemo {
		width: 38px;
		height: 38px;
		border-radius: 12px;
		display: grid;
		place-items: center;
		background: var(--surface2);
		font-size: 1.15rem;
		flex: none;
	}
	.lmain {
		flex: 1;
		min-width: 0;
	}
	.lmain b {
		display: block;
	}
	.lmain small {
		color: var(--muted);
		display: block;
		overflow: hidden;
		text-overflow: ellipsis;
		white-space: nowrap;
	}
	.amt {
		font-weight: 700;
		white-space: nowrap;
	}
	.x {
		width: 28px;
		height: 28px;
		flex: none;
		border: 0;
		border-radius: 8px;
		background: transparent;
		color: var(--muted);
	}
	.x:hover {
		background: var(--surface2);
		color: var(--neg);
	}
	.chk {
		width: 24px;
		height: 24px;
		flex: none;
		border-radius: 8px;
		border: 2px solid var(--muted);
		background: transparent;
		color: var(--on-accent);
		font-weight: 800;
		font-size: 0.8rem;
		display: grid;
		place-items: center;
		padding: 0;
	}
	.chk.on {
		background: var(--accent);
		border-color: var(--accent);
	}
	.tasks li.done .lmain b,
	.mini li.done span {
		text-decoration: line-through;
		opacity: 0.5;
	}
	.pri {
		font-size: 0.72rem;
		font-weight: 700;
		padding: 3px 9px;
		border-radius: 99px;
		border: 1px solid currentColor;
	}
	.pri.tinggi { color: var(--neg); }
	.pri.sedang { color: var(--warn); }
	.pri.rendah { color: var(--pos); }
	.mini {
		list-style: none;
		margin: 0;
		padding: 0;
		display: grid;
		gap: 10px;
	}
	.mini li {
		display: flex;
		align-items: center;
		gap: 10px;
	}
	.mini li span {
		flex: 1;
		min-width: 0;
		overflow: hidden;
		text-overflow: ellipsis;
		white-space: nowrap;
	}
	.mini li small {
		color: var(--muted);
	}

	/* ===== ANGGARAN & TABUNGAN ===== */
	.budget,
	.goals {
		list-style: none;
		margin: 0;
		padding: 0;
		display: grid;
		gap: 14px;
	}
	.btop {
		display: flex;
		justify-content: space-between;
		align-items: center;
		gap: 8px;
		margin-bottom: 6px;
		font-size: 0.9rem;
	}
	.bnums {
		display: flex;
		align-items: center;
		gap: 6px;
		color: var(--muted);
		font-size: 0.82rem;
	}
	.bnums input {
		width: 96px;
		padding: 5px 8px;
		border-radius: 8px;
		font-size: 0.82rem;
	}
	.gtop {
		display: flex;
		align-items: center;
		gap: 12px;
		margin-bottom: 8px;
	}
	.gtop > div {
		flex: 1;
		min-width: 0;
	}
	.gtop b {
		display: block;
	}
	.gtop small {
		color: var(--muted);
	}
	.gemo {
		font-size: 1.5rem;
	}
	.gpct {
		font-family: 'Bricolage Grotesque', sans-serif;
		font-weight: 800;
		color: var(--accent);
	}

	/* ===== TIMER ===== */
	.timer .chips {
		margin-bottom: 0;
	}

	/* ===== KEBIASAAN ===== */
	.hhead,
	.hrow {
		display: grid;
		grid-template-columns: minmax(120px, 1.8fr) repeat(7, minmax(30px, 1fr)) 30px;
		gap: 6px;
		align-items: center;
	}
	.hhead span {
		text-align: center;
		font-size: 0.72rem;
		color: var(--muted);
		line-height: 1.25;
	}
	.hhead span.cur {
		color: var(--accent);
		font-weight: 700;
	}
	.hrow {
		padding: 10px 0;
		border-top: 1px solid var(--line);
	}
	.hname {
		display: flex;
		align-items: center;
		gap: 10px;
		min-width: 0;
	}
	.hname b {
		display: block;
		font-size: 0.92rem;
	}
	.hname small {
		color: var(--muted);
		font-size: 0.74rem;
	}
	.hemo {
		font-size: 1.4rem;
	}
	.dot {
		width: 100%;
		max-width: 38px;
		aspect-ratio: 1;
		justify-self: center;
		border-radius: 50%;
		border: 2px solid var(--line);
		background: transparent;
		font-weight: 800;
		color: var(--on-accent);
		padding: 0;
		transition: transform 0.1s;
	}
	.dot.cur {
		border-color: var(--muted);
	}
	.dot.on {
		background: var(--accent);
		border-color: var(--accent);
	}
	.dot:active {
		transform: scale(0.9);
	}
	.hstat {
		list-style: none;
		margin: 0;
		padding: 0;
		display: grid;
		gap: 12px;
	}
	.hstat li {
		display: grid;
		grid-template-columns: minmax(130px, 1fr) 2fr 44px 70px;
		gap: 12px;
		align-items: center;
	}
	.hstat small {
		color: var(--muted);
		text-align: right;
	}

	/* ===== KESEHATAN ===== */
	.glasses {
		display: grid;
		grid-template-columns: repeat(auto-fill, minmax(40px, 1fr));
		gap: 6px;
	}
	.glass {
		aspect-ratio: 1;
		border-radius: 12px;
		border: 1px solid var(--line);
		background: var(--surface2);
		font-size: 1.2rem;
		filter: grayscale(1);
		opacity: 0.45;
		padding: 0;
		transition: all 0.15s;
	}
	.glass.on {
		filter: none;
		opacity: 1;
		border-color: var(--accent);
	}
	.bigin input {
		font-size: 1.6rem;
		font-family: 'Bricolage Grotesque', sans-serif;
		font-weight: 700;
		padding: 12px 14px;
	}
	.jlist {
		list-style: none;
		margin: 16px 0 0;
		padding: 0;
		display: grid;
		gap: 10px;
	}
	.jlist li {
		display: flex;
		gap: 12px;
		align-items: baseline;
	}
	.jlist button {
		flex: none;
		min-width: 64px;
		padding: 4px 10px;
		border-radius: 99px;
		border: 1px solid var(--line);
		background: var(--surface2);
		font-size: 0.78rem;
	}
	.jlist p {
		margin: 0;
		color: var(--muted);
		font-size: 0.9rem;
	}

	/* ===== STARTER ===== */
	.starter {
		display: flex;
		justify-content: space-between;
		align-items: center;
		gap: 16px;
		flex-wrap: wrap;
		border-style: dashed;
	}
	.starter h3 {
		margin-bottom: 4px;
	}
	.starter p {
		margin: 0;
		max-width: 54ch;
	}

	/* ===== MODAL ===== */
	.overlay {
		position: fixed;
		inset: 0;
		z-index: 50;
		background: rgba(5, 8, 20, 0.6);
		backdrop-filter: blur(4px);
		display: grid;
		place-items: center;
		padding: 16px;
	}
	.modal {
		width: min(560px, 100%);
		max-height: 90vh;
		overflow: auto;
		padding: 22px;
		border-radius: 24px;
		background: var(--bg2);
		border: 1px solid var(--line);
		box-shadow: 0 30px 80px rgba(0, 0, 0, 0.4);
		display: grid;
		gap: 4px;
	}
	.app[data-theme='sakura'] .modal {
		background: #fff;
	}
	.mtop {
		display: flex;
		justify-content: space-between;
		align-items: center;
		margin-bottom: 12px;
	}
	.setgroup {
		margin-top: 18px;
		display: grid;
		gap: 8px;
	}
	.setgroup .lbl {
		font-size: 0.8rem;
		color: var(--muted);
	}
	.themegrid {
		display: grid;
		grid-template-columns: repeat(4, 1fr);
		gap: 8px;
	}
	.tcard {
		display: grid;
		justify-items: center;
		gap: 8px;
		padding: 12px 6px;
		border-radius: 14px;
		border: 2px solid var(--line);
		background: var(--surface);
		font-size: 0.82rem;
	}
	.tcard i {
		width: 34px;
		height: 34px;
		border-radius: 50%;
		background: linear-gradient(135deg, var(--sb) 50%, var(--sa) 50%);
		box-shadow: inset 0 0 0 1px rgba(128, 128, 128, 0.45);
	}
	.tcard.on {
		border-color: var(--accent);
	}

	.toast {
		position: fixed;
		left: 50%;
		bottom: 28px;
		transform: translateX(-50%);
		z-index: 80;
		padding: 11px 18px;
		border-radius: 14px;
		background: var(--accent);
		color: var(--on-accent);
		font-weight: 700;
		box-shadow: var(--shadow);
		max-width: calc(100vw - 32px);
	}

	/* ===== STATUS DATABASE ===== */
	code {
		font-size: 0.85em;
		padding: 1px 6px;
		border-radius: 6px;
		background: var(--surface2);
	}
	.syncpill {
		display: inline-flex;
		align-items: center;
		gap: 7px;
		height: 38px;
		padding: 0 13px;
		border-radius: 999px;
		border: 1px solid var(--line);
		background: var(--surface);
		font-size: 0.8rem;
		color: var(--muted);
	}
	.syncpill i {
		width: 8px;
		height: 8px;
		border-radius: 50%;
		background: var(--muted);
	}
	.syncpill.idle i { background: var(--pos); box-shadow: 0 0 8px var(--pos); }
	.syncpill.saving i,
	.syncpill.pulling i { background: var(--warn); animation: pulse 1s ease-in-out infinite; }
	.syncpill.error i { background: var(--neg); }
	@keyframes pulse { 50% { opacity: 0.25; } }
	.logout { white-space: nowrap; }

	/* =====================================================
	   AUTH: LOGIN & REGISTER
	===================================================== */
	.auth-screen {
		grid-column: 1 / -1;
		width: 100%;
		min-height: 100vh;
		min-height: 100dvh;
		display: grid;
		place-items: center;
		padding: 24px;
		position: relative;
		z-index: 2;
	}
	.auth-shell {
		width: min(1040px, 100%);
		display: grid;
		grid-template-columns: minmax(0, 1.1fr) minmax(0, 0.9fr);
		gap: clamp(24px, 5vw, 64px);
		align-items: center;
	}

	/* panel kiri */
	.auth-hero {
		display: grid;
		gap: 20px;
		animation: authUp 0.7s ease both;
	}
	.auth-hero h2 {
		font-size: clamp(2.2rem, 4.6vw, 3.4rem);
		line-height: 1.05;
		letter-spacing: -0.03em;
	}
	.auth-hero .grad {
		background: linear-gradient(90deg, var(--accent), var(--accent2));
		-webkit-background-clip: text;
		background-clip: text;
		color: transparent;
	}
	.auth-hero .lead {
		margin: 0;
		max-width: 44ch;
		color: var(--muted);
		font-size: 1.02rem;
	}
	.showcase {
		position: relative;
		height: 230px;
		margin: 6px 0;
	}
	.sc {
		position: absolute;
		display: grid;
		gap: 3px;
		padding: 14px 16px;
		border-radius: 18px;
		background: var(--surface);
		border: 1px solid var(--line);
		box-shadow: var(--shadow);
		backdrop-filter: blur(14px) saturate(1.25);
		-webkit-backdrop-filter: blur(14px) saturate(1.25);
	}
	.sc .lbl,
	.sc small {
		font-size: 0.76rem;
		color: var(--muted);
	}
	.sc b {
		font-family: 'Bricolage Grotesque', sans-serif;
		letter-spacing: -0.01em;
	}
	.sc1 {
		left: 0;
		top: 8px;
		min-width: 210px;
		animation: floaty 7s ease-in-out infinite;
	}
	.sc1 b {
		font-size: 1.5rem;
	}
	.sc1 small.pos {
		color: var(--pos);
	}
	.sc2 {
		left: 46%;
		top: 0;
		display: flex;
		align-items: center;
		gap: 12px;
		animation: floaty 8s ease-in-out -2s infinite;
	}
	.sc3 {
		left: 24%;
		top: 112px;
		display: flex;
		align-items: center;
		gap: 12px;
		animation: floaty 9s ease-in-out -4s infinite;
	}
	.sc2 > div:last-child b,
	.sc3 > div b {
		display: block;
		font-size: 1rem;
	}
	.mring {
		width: 52px;
		height: 52px;
		border-radius: 50%;
		display: grid;
		place-items: center;
		background: conic-gradient(var(--accent) calc(var(--p) * 1%), var(--surface2) 0);
		position: relative;
	}
	.mring::before {
		content: '';
		position: absolute;
		inset: 6px;
		border-radius: 50%;
		background: var(--bg);
	}
	.mring b {
		position: relative;
		font-size: 0.95rem;
	}
	.semo {
		font-size: 1.6rem;
	}
	.perks {
		list-style: none;
		margin: 0;
		padding: 0;
		display: flex;
		gap: 8px;
		flex-wrap: wrap;
	}
	.perks li {
		padding: 7px 13px;
		border-radius: 99px;
		border: 1px solid var(--line);
		background: var(--surface);
		font-size: 0.82rem;
		color: var(--muted);
	}

	/* kartu form */
	.auth-card {
		position: relative;
		width: 100%;
		padding: clamp(22px, 4vw, 34px);
		border-radius: 28px;
		background: var(--surface);
		border: 1px solid var(--line);
		box-shadow: 0 30px 80px rgba(0, 0, 0, 0.28), 0 0 60px var(--glow);
		backdrop-filter: blur(20px) saturate(1.35);
		-webkit-backdrop-filter: blur(20px) saturate(1.35);
		animation: authUp 0.6s 0.08s ease both;
	}
	.auth-card::before {
		content: '';
		position: absolute;
		inset: 0;
		border-radius: inherit;
		padding: 1px;
		background: linear-gradient(140deg, color-mix(in srgb, var(--accent) 70%, transparent), transparent 40%, color-mix(in srgb, var(--accent2) 50%, transparent));
		-webkit-mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
		-webkit-mask-composite: xor;
		mask-composite: exclude;
		pointer-events: none;
		opacity: 0.7;
	}
	.auth-card.single {
		max-width: 430px;
		text-align: center;
		display: grid;
		justify-items: center;
		gap: 8px;
	}
	.auth-card.single h1 {
		font-size: 2rem;
	}
	.auth-card.single p {
		margin: 0;
		color: var(--muted);
	}
	.logo.pulse {
		animation: pulse 1.2s ease-in-out infinite;
	}
	.auth-mbrand {
		display: none;
		align-items: center;
		gap: 10px;
		margin-bottom: 18px;
		font-family: 'Bricolage Grotesque', sans-serif;
		font-size: 1.15rem;
	}

	/* tab geser */
	.auth-tabs {
		position: relative;
		display: grid;
		grid-template-columns: 1fr 1fr;
		padding: 5px;
		border-radius: 16px;
		background: var(--surface2);
		border: 1px solid var(--line);
	}
	.auth-tabs .ind {
		position: absolute;
		top: 5px;
		bottom: 5px;
		left: 5px;
		width: calc(50% - 5px);
		border-radius: 12px;
		background: var(--accent);
		box-shadow: 0 6px 18px var(--glow);
		transition: transform 0.32s cubic-bezier(0.5, 0, 0.2, 1);
	}
	.auth-tabs[data-mode='register'] .ind {
		transform: translateX(100%);
	}
	.auth-tabs button {
		position: relative;
		z-index: 1;
		border: 0;
		background: transparent;
		padding: 10px;
		border-radius: 12px;
		font-weight: 700;
		color: var(--muted);
		transition: color 0.25s;
	}
	.auth-tabs button.active {
		color: var(--on-accent);
	}
	.auth-head {
		margin: 22px 0 18px;
		animation: authFade 0.4s ease both;
	}
	.auth-head h1 {
		font-size: clamp(1.4rem, 3vw, 1.75rem);
		letter-spacing: -0.02em;
		line-height: 1.15;
	}
	.auth-head p {
		margin: 6px 0 0;
		color: var(--muted);
		font-size: 0.92rem;
	}

	/* form */
	.auth-form {
		display: grid;
		gap: 16px;
	}
	.auth-form label {
		display: grid;
		gap: 7px;
		font-size: 0.82rem;
		color: var(--muted);
		font-weight: 500;
	}
	.field {
		position: relative;
		display: flex;
		align-items: center;
	}
	.field > svg {
		position: absolute;
		left: 14px;
		color: var(--muted);
		pointer-events: none;
		transition: color 0.2s;
	}
	.field input {
		width: 100%;
		height: 50px;
		padding: 0 46px 0 44px;
		border-radius: 14px;
		border: 1px solid var(--line);
		background: var(--surface2);
		color: var(--text);
		color-scheme: dark;
		font-size: 0.95rem;
		transition: border-color 0.2s, box-shadow 0.2s, background 0.2s;
	}
	.app[data-theme='sakura'] .field input {
		color-scheme: light;
	}
	.field input::placeholder {
		color: color-mix(in srgb, var(--muted) 70%, transparent);
	}
	.field input:focus {
		outline: none;
		border-color: var(--accent);
		box-shadow: 0 0 0 4px color-mix(in srgb, var(--accent) 22%, transparent);
	}
	.field:focus-within > svg {
		color: var(--accent);
	}
	.eye {
		position: absolute;
		right: 8px;
		width: 36px;
		height: 36px;
		display: grid;
		place-items: center;
		border: 0;
		border-radius: 10px;
		background: transparent;
		color: var(--muted);
	}
	.eye:hover {
		background: var(--surface);
		color: var(--text);
	}
	.auth-submit {
		display: flex;
		align-items: center;
		justify-content: center;
		gap: 10px;
		height: 50px;
		margin-top: 4px;
		border-radius: 14px;
		font-size: 1rem;
		box-shadow: 0 10px 26px var(--glow);
	}
	.auth-submit span {
		transition: transform 0.2s;
	}
	.auth-submit:hover:not(:disabled) span {
		transform: translateX(4px);
	}
	.auth-submit:disabled {
		opacity: 0.8;
		cursor: wait;
	}
	.spin {
		width: 16px;
		height: 16px;
		border-radius: 50%;
		border: 2.5px solid color-mix(in srgb, var(--on-accent) 30%, transparent);
		border-top-color: var(--on-accent);
		animation: spin 0.7s linear infinite;
	}
	.auth-foot {
		margin: 18px 0 0;
		text-align: center;
		color: var(--muted);
		font-size: 0.88rem;
	}
	.auth-alert {
		margin: 0 0 14px;
		padding: 11px 14px;
		border-radius: 12px;
		font-size: 0.86rem;
		line-height: 1.4;
		animation: authFade 0.3s ease both;
	}
	.auth-alert.error {
		color: var(--neg);
		background: color-mix(in srgb, var(--neg) 14%, transparent);
		border: 1px solid color-mix(in srgb, var(--neg) 35%, transparent);
	}
	.auth-alert.success {
		color: var(--pos);
		background: color-mix(in srgb, var(--pos) 14%, transparent);
		border: 1px solid color-mix(in srgb, var(--pos) 35%, transparent);
	}

	@keyframes authUp {
		from { opacity: 0; transform: translateY(18px); }
		to { opacity: 1; transform: none; }
	}
	@keyframes authFade {
		from { opacity: 0; transform: translateY(6px); }
		to { opacity: 1; transform: none; }
	}
	@keyframes floaty {
		50% { transform: translateY(-10px); }
	}
	@keyframes spin {
		to { transform: rotate(360deg); }
	}

	/* ===== NAV BAWAH ===== */
	.bottom {
		display: none;
	}

	/* ===== RESPONSIF ===== */
	@media (max-width: 1180px) {
		.s4 { grid-column: span 6; }
		.s8 { grid-column: span 12; }
	}
	@media (max-width: 900px) {
		.auth-shell {
			grid-template-columns: minmax(0, 1fr);
			max-width: 460px;
		}
		.auth-hero {
			display: none;
		}
		.auth-mbrand {
			display: flex;
		}
	}
	@media (max-width: 860px) {
		.app {
			grid-template-columns: minmax(0, 1fr);
		}
		.side {
			display: none;
		}
		.main {
			padding-top: 14px;
			padding-bottom: 104px;
		}
		.mhead {
			display: flex;
			justify-content: space-between;
			align-items: center;
			margin-bottom: 16px;
		}
		.mclock {
			display: flex;
			align-items: baseline;
			gap: 4px;
			font-family: 'Bricolage Grotesque', sans-serif;
			font-weight: 800;
			font-size: 1.4rem;
			font-variant-numeric: tabular-nums;
		}
		.mclock small {
			color: var(--accent);
			font-size: 0.7em;
		}
		.gearbtn {
			display: grid;
		}
		.bottom {
			display: grid;
			grid-template-columns: repeat(5, 1fr);
			position: fixed;
			left: 10px;
			right: 10px;
			bottom: calc(10px + env(safe-area-inset-bottom, 0px));
			z-index: 40;
			padding: 6px;
			border-radius: 22px;
			background: var(--bg2);
			border: 1px solid var(--line);
			box-shadow: 0 12px 34px rgba(0, 0, 0, 0.35);
		}
		.app[data-theme='sakura'] .bottom {
			background: #fff;
		}
		.bottom button {
			display: grid;
			justify-items: center;
			gap: 2px;
			padding: 8px 2px;
			border: 0;
			border-radius: 16px;
			background: transparent;
			color: var(--muted);
			font-size: 0.68rem;
		}
		.bottom button.active {
			background: var(--accent);
			color: var(--on-accent);
			font-weight: 700;
		}
		.toast {
			bottom: 108px;
		}
	}
	@media (max-width: 700px) {
		.s4,
		.s6,
		.s8 {
			grid-column: span 12;
		}
		.hero {
			padding: 18px;
			grid-template-columns: minmax(0, 1fr);
		}
		.hero-r {
			max-width: none;
			width: 100%;
			grid-template-columns: auto 1fr;
			justify-items: start;
			text-align: left;
			align-items: center;
		}
		.tiles {
			grid-template-columns: repeat(2, minmax(0, 1fr));
		}
		.hhead,
		.hrow {
			grid-template-columns: minmax(92px, 1.6fr) repeat(7, minmax(22px, 1fr)) 26px;
			gap: 3px;
		}
		.hemo {
			display: none;
		}
		.hstat li {
			grid-template-columns: 1fr 44px;
		}
		.hstat li .meter {
			grid-column: 1 / -1;
			order: 3;
		}
		.hstat li small {
			display: none;
		}
		.three {
			grid-template-columns: 1fr;
		}
		.themegrid {
			grid-template-columns: repeat(2, 1fr);
		}
		.search {
			max-width: none;
		}
		.inline.add {
			flex-wrap: wrap;
		}
		.inline.add input[type='text']:not(.emo) {
			flex: 1 1 140px;
		}
		.btop {
			flex-wrap: wrap;
		}
		.tools {
			width: 100%;
			justify-content: space-between;
		}
	}
	@media (max-width: 420px) {
		.tiles {
			grid-template-columns: 1fr;
		}
	}
	@media (prefers-reduced-motion: reduce) {
		* {
			transition: none !important;
		}
		.blob, .rays, .mist, .sun, .wave, .layers, .hero, .hero::after,
		.sc, .auth-hero, .auth-card, .auth-head, .spin, .logo.pulse {
			animation: none !important;
		}
	}
</style>