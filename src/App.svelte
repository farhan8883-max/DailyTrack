<script>
	import { onMount } from 'svelte';
	import { createClient } from '@supabase/supabase-js';

	/* =====================================================
	   PASAR DIGITAL — Svelte 5 + Supabase (1 file)
	   Role: admin & user.
	   WAJIB jalankan 1x di Supabase SQL Editor (untuk multi foto):
	     alter table public.products add column if not exists images text[] not null default '{}';
	===================================================== */
	const sb = createClient(import.meta.env.VITE_SUPABASE_URL, import.meta.env.VITE_SUPABASE_ANON_KEY);

	const rp = (n) => new Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', maximumFractionDigits: 0 }).format(n || 0);
	const fdate = (s) => new Date(s).toLocaleDateString('id-ID', { day: 'numeric', month: 'short', year: 'numeric' });
	const safe = (n) => n.replace(/[^\w.-]/g, '_');
	const STATUS = {
		pending_payment: ['Menunggu pembayaran', 'warn'],
		waiting_verification: ['Menunggu verifikasi', 'info'],
		completed: ['Selesai', 'ok'],
		rejected: ['Ditolak', 'bad']
	};
	const icons = { Semua: 'grid_view', Template: 'dashboard_customize', Ebook: 'menu_book', Preset: 'photo_camera', Kursus: 'school', Aplikasi: 'apps', Musik: 'headphones', Font: 'text_fields', Desain: 'palette', Bisnis: 'business_center' };
	const icon = (c) => icons[c] || 'auto_awesome';
	const off = (p) => (p.old_price && p.old_price > p.price ? Math.round((1 - p.price / p.old_price) * 100) : 0);
	const hues = [248, 12, 160, 38, 300, 200];
	const hue = (id) => hues[[...String(id)].reduce((a, c) => a + c.charCodeAt(0), 0) % hues.length];
	const MAX_IMG = 8;

	/* daftar foto produk: pakai kolom images, kalau kosong jatuh ke cover_url */
	const imgsOf = (p) => (!p ? [] : p.images?.length ? p.images : p.cover_url ? [p.cover_url] : []);
	const cov = (p) => imgsOf(p)[0] || '';
	const bg = (u) => (u ? `background-image:url("${u}")` : '');

	/* logo bank / e-wallet */
	const BANKS = [['bca', 'BCA', '#0060AF'], ['bri', 'BRI', '#00529C'], ['bni', 'BNI', '#E8601C'], ['mandiri', 'mandiri', '#00386C'], ['dana', 'DANA', '#118EEA'], ['gopay', 'GoPay', '#00AA13'], ['ovo', 'OVO', '#4C2A86']];
	const bankOf = (n) => {
		const s = (n || '').toLowerCase();
		const b = BANKS.find((x) => s.includes(x[0]));
		return b ? [b[1], b[2]] : null;
	};

	/* ---------- STATE ---------- */
	let user = $state(null);
	let role = $state('user');
	let ready = $state(false);
	let view = $state('home'); // home | orders | admin
	let adminTab = $state('orders'); // orders | products | bank
	let products = $state([]);
	let orders = $state([]);
	let bank = $state({ bank_name: '', account_no: '', account_name: '', note: '' });
	let q = $state('');
	let cat = $state('Semua');
	let detail = $state(null);
	let gIdx = $state(0);
	let checkout = $state(null);
	let proofFile = $state(null);
	let proofUrl = $state('');
	let pendingBuy = null;
	let showAuth = $state(false);
	let authMode = $state('login');
	let email = $state('');
	let pass = $state('');
	let authErr = $state('');
	let authOk = $state('');
	let busy = $state(false);
	let toast = $state('');
	let toastT;
	let orderFilter = $state('all');
	let editing = $state(null); // form produk
	let gal = $state([]); // foto di form produk: { key, url, file? }
	let zipFile = null;

	/* ---------- TURUNAN ---------- */
	let isAdmin = $derived(role === 'admin');
	let cats = $derived(['Semua', ...new Set(products.map((p) => p.category).filter(Boolean))]);
	let shown = $derived(
		products.filter(
			(p) =>
				p.active &&
				(cat === 'Semua' || p.category === cat) &&
				(!q.trim() || `${p.title} ${p.description} ${p.category}`.toLowerCase().includes(q.trim().toLowerCase()))
		)
	);
	let featured = $derived(products.filter((p) => p.active && p.featured).slice(0, 6));
	let heroPicks = $derived((featured.length ? featured : products.filter((p) => p.active)).slice(0, 3));
	let ticks = $derived(products.filter((p) => p.active).map((p) => ({ i: icon(p.category), t: p.title })));
	let dImgs = $derived(imgsOf(detail));
	let loadingP = $state(true);
	let prog = $state(0);
	let stuck = $state(false);
	let showTop = $state(false);
	let splash = $state(true);
	let bgc;
	let curGlow;
	let myOrders = $derived(orders.filter((o) => o.user_id === user?.id));
	let ownedIds = $derived(new Set(myOrders.filter((o) => o.status === 'completed').map((o) => o.product_id)));
	let adminOrders = $derived(orders.filter((o) => orderFilter === 'all' || o.status === orderFilter));
	let waitingCount = $derived(orders.filter((o) => o.status === 'waiting_verification').length);
	let revenue = $derived(orders.filter((o) => o.status === 'completed').reduce((s, o) => s + Number(o.amount), 0));

	/* ---------- EFEK & ANIMASI ---------- */
	const reduced = typeof matchMedia !== 'undefined' && matchMedia('(prefers-reduced-motion: reduce)').matches;
	/* muncul halus saat di-scroll */
	function reveal(node) {
		if (reduced) return;
		node.classList.add('rv');
		const io = new IntersectionObserver(([e]) => {
			if (e.isIntersecting) {
				node.classList.add('in');
				io.disconnect();
			}
		}, { threshold: 0.12 });
		io.observe(node);
		return { destroy: () => io.disconnect() };
	}
	/* kartu miring 3D + sorot cahaya mengikuti kursor */
	function tilt(node) {
		if (reduced) return;
		const mv = (e) => {
			if (e.pointerType !== 'mouse') return;
			const r = node.getBoundingClientRect();
			const x = (e.clientX - r.left) / r.width;
			const y = (e.clientY - r.top) / r.height;
			node.style.setProperty('--mx', x * 100 + '%');
			node.style.setProperty('--my', y * 100 + '%');
			node.style.setProperty('--rx', (0.5 - y) * 7 + 'deg');
			node.style.setProperty('--ry', (x - 0.5) * 9 + 'deg');
		};
		const lv = () => {
			node.style.setProperty('--rx', '0deg');
			node.style.setProperty('--ry', '0deg');
		};
		node.addEventListener('pointermove', mv);
		node.addEventListener('pointerleave', lv);
		return { destroy() { node.removeEventListener('pointermove', mv); node.removeEventListener('pointerleave', lv); } };
	}
	/* hero: cahaya & kartu bergeser mengikuti kursor */
	function spot(node) {
		if (reduced) return;
		const mv = (e) => {
			const r = node.getBoundingClientRect();
			node.style.setProperty('--hx', e.clientX - r.left + 'px');
			node.style.setProperty('--hy', e.clientY - r.top + 'px');
			node.style.setProperty('--px', ((e.clientX - r.left) / r.width - 0.5).toFixed(3));
			node.style.setProperty('--py', ((e.clientY - r.top) / r.height - 0.5).toFixed(3));
		};
		const lv = () => { node.style.setProperty('--px', 0); node.style.setProperty('--py', 0); };
		node.addEventListener('pointermove', mv);
		node.addEventListener('pointerleave', lv);
		return { destroy() { node.removeEventListener('pointermove', mv); node.removeEventListener('pointerleave', lv); } };
	}
	/* angka berhitung naik */
	function count(node, v) {
		let cur = 0, raf;
		const run = (to) => {
			cancelAnimationFrame(raf);
			if (reduced) { node.textContent = cur = to; return; }
			const from = cur, t0 = performance.now();
			const step = (t) => {
				const k = Math.min(1, (t - t0) / 900);
				cur = Math.round(from + (to - from) * (1 - Math.pow(1 - k, 3)));
				node.textContent = cur;
				if (k < 1) raf = requestAnimationFrame(step);
			};
			raf = requestAnimationFrame(step);
		};
		run(v);
		return { update: run, destroy: () => cancelAnimationFrame(raf) };
	}
	function onScroll() {
		const h = document.documentElement;
		stuck = window.scrollY > 8;
		showTop = window.scrollY > 520;
		prog = h.scrollHeight > innerHeight ? window.scrollY / (h.scrollHeight - innerHeight) : 0;
	}

	/* tombol magnetik */
	function magnet(node) {
		if (reduced) return;
		const mv = (e) => {
			const r = node.getBoundingClientRect();
			node.style.translate = `${(e.clientX - r.left - r.width / 2) * 0.22}px ${(e.clientY - r.top - r.height / 2) * 0.3}px`;
		};
		const lv = () => (node.style.translate = '');
		node.addEventListener('pointermove', mv);
		node.addEventListener('pointerleave', lv);
		return { destroy() { node.removeEventListener('pointermove', mv); node.removeEventListener('pointerleave', lv); } };
	}
	/* riak air saat tombol diklik.
	   PERBAIKAN BUG: elemen ini dibuat lewat JS, jadi style-nya ditulis inline + Web Animations
	   (CSS .rip di <style> Svelte dibuang karena dianggap tidak terpakai -> bikin tombol filter jadi raksasa) */
	function ripple(e) {
		if (reduced) return;
		const b = e.target.closest?.('.solid, .ghost, .chips button, .tabs button');
		if (!b || b.disabled) return;
		const r = b.getBoundingClientRect();
		const d = Math.max(r.width, r.height) * 2;
		const el = document.createElement('span');
		el.setAttribute('aria-hidden', 'true');
		el.style.cssText = `position:absolute;pointer-events:none;border-radius:50%;background:currentColor;opacity:0;width:${d}px;height:${d}px;left:${e.clientX - r.left - d / 2}px;top:${e.clientY - r.top - d / 2}px`;
		b.appendChild(el);
		const a = el.animate([{ transform: 'scale(0)', opacity: 0.22 }, { transform: 'scale(1)', opacity: 0 }], { duration: 600, easing: 'ease-out' });
		a.onfinish = a.oncancel = () => el.remove();
	}
	/* konfeti perayaan */
	function confetti() {
		if (reduced) return;
		const c = document.createElement('canvas');
		c.style.cssText = 'position:fixed;inset:0;width:100%;height:100%;pointer-events:none;z-index:200';
		const d = Math.min(devicePixelRatio || 1, 2), W = innerWidth, H = innerHeight;
		c.width = W * d;
		c.height = H * d;
		document.body.appendChild(c);
		const x = c.getContext('2d');
		x.scale(d, d);
		const cols = ['#2f5bff', '#ff5a4d', '#ffc247', '#0f9d72', '#a56bff'];
		const ps = Array.from({ length: 160 }, () => ({ x: W / 2 + (Math.random() - 0.5) * 140, y: H * 0.62, vx: (Math.random() - 0.5) * 17, vy: -Math.random() * 19 - 6, s: Math.random() * 7 + 4, r: Math.random() * 6, vr: (Math.random() - 0.5) * 0.4, c: cols[(Math.random() * cols.length) | 0] }));
		let t = 0;
		const step = () => {
			t++;
			x.clearRect(0, 0, W, H);
			for (const p of ps) {
				p.vy += 0.45; p.vx *= 0.99; p.x += p.vx; p.y += p.vy; p.r += p.vr;
				x.save();
				x.translate(p.x, p.y);
				x.rotate(p.r);
				x.globalAlpha = Math.max(0, 1 - t / 150);
				x.fillStyle = p.c;
				x.fillRect(-p.s / 2, -p.s / 4, p.s, p.s / 2);
				x.restore();
			}
			if (t < 150) requestAnimationFrame(step);
			else c.remove();
		};
		step();
	}
	/* latar partikel yang saling terhubung & mengikuti kursor */
	onMount(() => {
		if (reduced || !bgc) return;
		const c = bgc.getContext('2d');
		let w = 0, h = 0, dots = [], raf, mx = -999, my = -999;
		const size = () => {
			const d = Math.min(devicePixelRatio || 1, 2);
			w = innerWidth; h = innerHeight;
			bgc.width = w * d; bgc.height = h * d;
			c.setTransform(d, 0, 0, d, 0, 0);
			dots = Array.from({ length: Math.min(Math.round((w * h) / 20000), 70) }, () => ({ x: Math.random() * w, y: Math.random() * h, vx: (Math.random() - 0.5) * 0.3, vy: (Math.random() - 0.5) * 0.3, r: Math.random() * 1.5 + 0.7 }));
		};
		const frame = () => {
			c.clearRect(0, 0, w, h);
			for (const p of dots) {
				p.x += p.vx; p.y += p.vy;
				if (p.x < 0 || p.x > w) p.vx *= -1;
				if (p.y < 0 || p.y > h) p.vy *= -1;
				c.fillStyle = 'rgba(47,91,255,.38)';
				c.beginPath(); c.arc(p.x, p.y, p.r, 0, 6.283); c.fill();
			}
			for (let i = 0; i < dots.length; i++) {
				const a = dots[i];
				for (let j = i + 1; j < dots.length; j++) {
					const b = dots[j], d = Math.hypot(a.x - b.x, a.y - b.y);
					if (d < 120) { c.strokeStyle = `rgba(47,91,255,${0.16 * (1 - d / 120)})`; c.beginPath(); c.moveTo(a.x, a.y); c.lineTo(b.x, b.y); c.stroke(); }
				}
				const dm = Math.hypot(a.x - mx, a.y - my);
				if (dm < 170) { c.strokeStyle = `rgba(255,90,77,${0.35 * (1 - dm / 170)})`; c.beginPath(); c.moveTo(a.x, a.y); c.lineTo(mx, my); c.stroke(); }
			}
			raf = requestAnimationFrame(frame);
		};
		const move = (e) => {
			mx = e.clientX; my = e.clientY;
			if (curGlow && e.pointerType === 'mouse') { curGlow.style.opacity = 1; curGlow.style.transform = `translate(${mx}px,${my}px)`; }
		};
		const vis = () => { cancelAnimationFrame(raf); if (!document.hidden) raf = requestAnimationFrame(frame); };
		size(); frame();
		addEventListener('resize', size);
		addEventListener('pointermove', move, { passive: true });
		document.addEventListener('visibilitychange', vis);
		return () => { cancelAnimationFrame(raf); removeEventListener('resize', size); removeEventListener('pointermove', move); document.removeEventListener('visibilitychange', vis); };
	});
	$effect(() => {
		if (ready) setTimeout(() => (splash = false), 900);
	});

	$effect(() => {
		if (ready && view === 'admin' && !isAdmin) view = 'home';
	});

	/* kembali ke foto pertama tiap buka produk baru */
	$effect(() => {
		detail?.id;
		gIdx = 0;
	});

	/* kunci scroll halaman saat modal terbuka */
	$effect(() => {
		const open = detail || checkout || showAuth || editing;
		document.body.style.overflow = open ? 'hidden' : '';
		return () => (document.body.style.overflow = '');
	});

	function notify(m) {
		toast = m;
		clearTimeout(toastT);
		toastT = setTimeout(() => (toast = ''), 3200);
	}

	/* ---------- GALERI DETAIL PRODUK ---------- */
	function go(d) {
		const n = dImgs.length;
		if (n < 2) return;
		gIdx = (gIdx + d + n) % n;
	}
	let tx = 0;
	const tStart = (e) => (tx = e.touches[0].clientX);
	const tEnd = (e) => {
		const dx = e.changedTouches[0].clientX - tx;
		if (Math.abs(dx) > 40) go(dx < 0 ? 1 : -1);
	};
	function onKey(e) {
		if (e.key === 'Escape') {
			detail = checkout = editing = null;
			showAuth = false;
		} else if (detail && e.key === 'ArrowRight') go(1);
		else if (detail && e.key === 'ArrowLeft') go(-1);
	}

	/* ---------- DATA ---------- */
	async function loadProducts() {
		const { data, error } = await sb.from('products').select('*').order('created_at', { ascending: false });
		loadingP = false;
		if (error) return notify('Gagal memuat produk: ' + error.message);
		products = data;
	}
	async function loadBank() {
		const { data } = await sb.from('payment_settings').select('*').eq('id', 1).maybeSingle();
		if (data) bank = data;
	}
	async function loadOrders() {
		if (!user) return (orders = []);
		const { data, error } = await sb
			.from('orders')
			.select('*, products(cover_url, file_path, file_name), shop_profiles(email)')
			.order('created_at', { ascending: false });
		if (error) return notify('Gagal memuat pesanan: ' + error.message);
		orders = data;
	}
	async function onUser(u) {
		user = u;
		role = 'user';
		if (u) {
			const { data } = await sb.from('shop_profiles').select('role').eq('id', u.id).maybeSingle();
			role = data?.role || 'user';
			showAuth = false;
			await Promise.all([loadProducts(), loadOrders()]);
			if (pendingBuy) {
				const id = pendingBuy;
				pendingBuy = null;
				const p = products.find((x) => x.id === id);
				if (p) detail = p; // kembali ke produk, user klik Beli lagi
			}
		} else {
			orders = [];
			view = 'home';
			await loadProducts();
		}
	}
	onMount(() => {
		loadProducts();
		loadBank();
		sb.auth.getSession().then(({ data }) => {
			onUser(data.session?.user ?? null);
			ready = true;
		});
		const { data } = sb.auth.onAuthStateChange((_e, s) => {
			if ((s?.user?.id ?? null) !== (user?.id ?? null)) onUser(s?.user ?? null);
		});
		return () => data.subscription.unsubscribe();
	});

	/* ---------- AUTH ---------- */
	function openAuth(mode = 'login') {
		authMode = mode;
		authErr = authOk = '';
		showAuth = true;
	}
	async function submitAuth(e) {
		e.preventDefault();
		busy = true;
		authErr = authOk = '';
		try {
			if (authMode === 'login') {
				const { error } = await sb.auth.signInWithPassword({ email: email.trim(), password: pass });
				if (error) throw error;
			} else {
				const { data, error } = await sb.auth.signUp({ email: email.trim(), password: pass });
				if (error) throw error;
				if (!data.session) authOk = 'Akun dibuat. Cek email untuk konfirmasi, lalu masuk.';
			}
			pass = '';
		} catch (err) {
			authErr = err.message || 'Gagal. Coba lagi.';
		}
		busy = false;
	}
	async function logout() {
		await sb.auth.signOut();
		notify('Berhasil keluar');
	}

	/* ---------- BELI ---------- */
	function pickProof(f) {
		if (proofUrl) URL.revokeObjectURL(proofUrl);
		proofFile = f || null;
		proofUrl = f && f.type.startsWith('image/') ? URL.createObjectURL(f) : '';
	}
	function openCheckout(o) {
		pickProof(null);
		checkout = o;
	}
	async function buy(p) {
		if (!user) {
			pendingBuy = p.id;
			detail = null;
			notify('Masuk dulu untuk membeli produk ini');
			return openAuth('login');
		}
		busy = true;
		const { data, error } = await sb.rpc('create_order', { p_product: p.id });
		busy = false;
		if (error) return notify(error.message);
		await loadOrders();
		detail = null;
		openCheckout(orders.find((o) => o.id === data.id) || data);
	}
	async function sendProof() {
		if (!proofFile) return notify('Pilih file bukti pembayaran dulu');
		if (proofFile.size > 5 * 1024 * 1024) return notify('Ukuran bukti maksimal 5 MB');
		busy = true;
		try {
			const path = `${user.id}/${checkout.id}-${Date.now()}-${safe(proofFile.name)}`;
			const up = await sb.storage.from('proofs').upload(path, proofFile);
			if (up.error) throw up.error;
			const { error } = await sb.rpc('submit_proof', { p_order: checkout.id, p_path: path });
			if (error) throw error;
			checkout = null;
			pickProof(null);
			view = 'orders';
			await loadOrders();
			notify('Bukti terkirim. Admin akan memverifikasi.');
			confetti();
		} catch (e) {
			notify('Gagal mengirim: ' + e.message);
		}
		busy = false;
	}
	async function openSigned(bucket, path, download) {
		const { data, error } = await sb.storage.from(bucket).createSignedUrl(path, 120, download ? { download } : undefined);
		if (error) return notify('Tidak bisa membuka file: ' + error.message);
		window.open(data.signedUrl, '_blank');
	}
	const downloadOrder = (o) =>
		o.products?.file_path ? openSigned('deliverables', o.products.file_path, o.products.file_name || true) : notify('File belum tersedia, hubungi admin');

	/* ---------- ADMIN: PESANAN ---------- */
	async function setStatus(o, status) {
		if (status === 'completed' && !o.products?.file_path && !confirm('Produk ini belum punya file. Tetap setujui?')) return;
		const { error } = await sb.from('orders').update({ status, updated_at: new Date().toISOString() }).eq('id', o.id);
		if (error) return notify(error.message);
		await loadOrders();
		notify(status === 'completed' ? 'Pesanan disetujui. User bisa mengunduh file.' : 'Pesanan ditolak');
		if (status === 'completed') confetti();
	}

	/* ---------- ADMIN: PRODUK ---------- */
	const blank = () => ({ id: null, title: '', description: '', price: '', category: 'Template', old_price: '', featured: false, featuresText: '', active: true, file_path: '', file_name: '' });
	function clearGal() {
		gal.forEach((g) => g.file && URL.revokeObjectURL(g.url));
		gal = [];
	}
	function editProduct(p) {
		zipFile = null;
		clearGal();
		gal = imgsOf(p).map((u) => ({ key: u, url: u }));
		editing = p ? { ...p, featuresText: (p.features || []).join('\n') } : blank();
	}
	function closeEditor() {
		clearGal();
		editing = null;
	}
	function addFiles(list) {
		const next = [...gal];
		for (const f of Array.from(list || [])) {
			if (!f.type.startsWith('image/')) { notify(`"${f.name}" bukan gambar`); continue; }
			if (f.size > 5 * 1024 * 1024) { notify(`"${f.name}" lebih dari 5 MB`); continue; }
			if (next.length >= MAX_IMG) { notify(`Maksimal ${MAX_IMG} foto`); break; }
			next.push({ key: crypto.randomUUID(), url: URL.createObjectURL(f), file: f });
		}
		gal = next;
	}
	function moveImg(i, d) {
		const j = i + d;
		if (j < 0 || j >= gal.length) return;
		const next = [...gal];
		[next[i], next[j]] = [next[j], next[i]];
		gal = next;
	}
	function dropImg(i) {
		if (gal[i].file) URL.revokeObjectURL(gal[i].url);
		gal = gal.filter((_, k) => k !== i);
	}
	async function saveProduct(e) {
		e.preventDefault();
		busy = true;
		try {
			const f = editing;
			let { file_path, file_name } = f;
			const urls = [];
			for (const g of gal) {
				if (!g.file) { urls.push(g.url); continue; }
				const key = `${crypto.randomUUID()}-${safe(g.file.name)}`;
				const r = await sb.storage.from('covers').upload(key, g.file);
				if (r.error) throw r.error;
				urls.push(sb.storage.from('covers').getPublicUrl(key).data.publicUrl);
			}
			if (zipFile) {
				const key = `${crypto.randomUUID()}/${safe(zipFile.name)}`;
				const r = await sb.storage.from('deliverables').upload(key, zipFile);
				if (r.error) throw r.error;
				file_path = key;
				file_name = zipFile.name;
			}
			const row = {
				title: f.title.trim(),
				description: f.description.trim(),
				price: Number(f.price) || 0,
				category: f.category.trim() || 'Lainnya',
				features: f.featuresText.split('\n').map((s) => s.trim()).filter(Boolean),
				active: f.active,
				featured: f.featured,
				old_price: Number(f.old_price) || null,
				cover_url: urls[0] || null,
				images: urls,
				file_path: file_path || null,
				file_name: file_name || null
			};
			const write = (r) => (f.id ? sb.from('products').update(r).eq('id', f.id) : sb.from('products').insert(r));
			let res = await write(row);
			let warn = '';
			if (res.error && /images/i.test(res.error.message)) {
				/* kolom images belum ada: simpan tanpa galeri (hanya sampul) */
				const { images, ...rest } = row;
				res = await write(rest);
				warn = ' (kolom "images" belum ada di Supabase, hanya foto pertama yang tersimpan)';
			}
			if (res.error) throw res.error;
			closeEditor();
			await loadProducts();
			notify('Produk tersimpan' + warn);
		} catch (err) {
			notify('Gagal menyimpan: ' + err.message);
		}
		busy = false;
	}
	async function delProduct(p) {
		if (!confirm(`Hapus produk "${p.title}"? Riwayat pesanan tetap tersimpan.`)) return;
		const { error } = await sb.from('products').delete().eq('id', p.id);
		if (error) return notify(error.message);
		await loadProducts();
	}
	async function saveBank(e) {
		e.preventDefault();
		const { error } = await sb.from('payment_settings').upsert({ ...bank, id: 1 });
		notify(error ? error.message : 'Rekening tersimpan');
	}
	const copy = (t) => navigator.clipboard?.writeText(t).then(() => notify('Disalin'));
</script>

<svelte:head>
	<title>Pasar Digital</title>
	<meta name="viewport" content="width=device-width, initial-scale=1" />
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
	<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Rounded:opsz,wght,FILL,GRAD@24,500,1,0&display=swap" rel="stylesheet" />
	<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,500;9..144,600&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
</svelte:head>
<svelte:window onpointerdown={ripple} onscroll={onScroll} onkeydown={onKey} />

{#snippet bankLogo(name)}
	{@const k = bankOf(name)}
	{#if k}
		<svg class="bl" viewBox="0 0 96 40" role="img" aria-label={k[0]}>
			<rect width="96" height="40" rx="10" fill={k[1]} />
			<text x="48" y="27.5" text-anchor="middle" font-family="Arial Black, Arial, sans-serif" font-weight="900" font-size={k[0].length > 4 ? 17 : 23} fill="#fff" letter-spacing=".5">{k[0]}</text>
		</svg>
	{:else}
		<span class="bl gen material-symbols-rounded">account_balance</span>
	{/if}
{/snippet}

{#snippet tile(p, big)}
	{@const n = imgsOf(p).length}
	<button class="card" class:big use:tilt use:reveal onclick={() => (detail = p)} style="--h:{hue(p.id)}">
		<div class="cover" class:ph={!cov(p)} style={bg(cov(p))}>
			{#if !cov(p)}<span class="material-symbols-rounded">{icon(p.category)}</span><em>{p.title}</em>{/if}
			{#if off(p)}<i class="disc">-{off(p)}%</i>{/if}
			{#if ownedIds.has(p.id)}<i class="own">Sudah dimiliki</i>{/if}
			{#if n > 1}<i class="more"><span class="material-symbols-rounded">photo_library</span>{n}</i>{/if}
		</div>
		<div class="cbody">
			<small>{p.category}</small>
			<h3>{p.title}</h3>
			<p>{p.description}</p>
			<div class="cfoot">
				<b>{p.price ? rp(p.price) : 'Gratis'}{#if off(p)}<s>{rp(p.old_price)}</s>{/if}</b>
				<span class="go">Detail</span>
			</div>
		</div>
	</button>
{/snippet}

<div class="app">
	<canvas class="bgc" bind:this={bgc} aria-hidden="true"></canvas>
	<div class="cursor" bind:this={curGlow} aria-hidden="true"></div>
	<header class="bar" class:stuck>
		<i class="prog" style="transform:scaleX({prog})"></i>
		<button class="brand" onclick={() => (view = 'home')}><span class="mark">P</span>Pasar Digital</button>
		<nav>
			<button class:on={view === 'home'} onclick={() => (view = 'home')}>Produk</button>
			{#if user}<button class:on={view === 'orders'} onclick={() => (view = 'orders')}>Pesanan saya</button>{/if}
			{#if isAdmin}<button class:on={view === 'admin'} onclick={() => (view = 'admin')}>Admin{#if waitingCount}<b class="badge">{waitingCount}</b>{/if}</button>{/if}
		</nav>
		<div class="who">
			{#if user}
				<span class="mail"><span class="mt">{user.email}</span>{#if isAdmin}<i class="role">Admin</i>{/if}</span>
				<button class="ghost" onclick={logout}>Keluar</button>
			{:else}
				<button class="ghost" onclick={() => openAuth('login')}>Masuk</button>
				<button class="solid" use:magnet onclick={() => openAuth('register')}>Daftar</button>
			{/if}
		</div>
	</header>

	<main>
		{#key view}<div class="page">
		<!-- ================= BERANDA ================= -->
		{#if view === 'home'}
			<section class="hero" use:spot>
				<i class="orb o1"></i><i class="orb o2"></i>
				<div class="hl">
					<h1>{#each 'Karya digital terbaik untuk bisnis dan kreativitasmu.'.split(' ') as w, i}<span class="w" style="--i:{i}">{w}</span>{' '}{/each}</h1>
					<p>Template, ebook, preset, dan kursus siap pakai. Transfer, kirim bukti, lalu unduh filenya setelah diverifikasi.</p>
					<div class="cta">
						<button class="solid" use:magnet onclick={() => document.getElementById('katalog')?.scrollIntoView({ behavior: 'smooth' })}>Jelajahi produk</button>
						<button class="ghostd" onclick={() => document.getElementById('cara')?.scrollIntoView({ behavior: 'smooth' })}>Cara belanja</button>
					</div>
					<label class="searchbox">
						<svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" aria-hidden="true"><circle cx="11" cy="11" r="7" /><path d="m20 20-3.5-3.5" /></svg>
						<input type="search" placeholder="Cari template, ebook, preset…" bind:value={q} aria-label="Cari produk" />
					</label>
					<ul class="trust">
						<li><b use:count={products.filter((p) => p.active).length}>0</b> produk siap unduh</li>
						<li>Pembayaran transfer bank</li>
						<li>Update gratis</li>
					</ul>
				</div>
				{#if heroPicks.length}
					<div class="hr">
						{#each heroPicks as p, i (p.id)}
							<button class="hcard c{i}" style="--h:{hue(p.id)}" onclick={() => (detail = p)}>
								<div class="hcov" class:ph={!cov(p)} style={bg(cov(p))}>
									{#if !cov(p)}<span class="material-symbols-rounded">{icon(p.category)}</span>{/if}
								</div>
								<b>{p.title}</b>
								<small>{p.price ? rp(p.price) : 'Gratis'}</small>
							</button>
						{/each}
					</div>
				{/if}
			</section>

			{#if ticks.length > 3}
				<div class="ticker" aria-hidden="true"><div class="track">{#each [...ticks, ...ticks] as t}<span><i class="material-symbols-rounded">{t.i}</i>{t.t}</span>{/each}</div></div>
			{/if}

			{#if featured.length && !q.trim() && cat === 'Semua'}
				<h2 class="sec">Terlaris minggu ini</h2>
				<div class="rail">
					{#each featured as p (p.id)}{@render tile(p, true)}{/each}
				</div>
			{/if}

			<h2 class="sec" id="katalog">Semua produk</h2>
			<div class="chips">
				{#each cats as c}<button class:on={cat === c} onclick={() => (cat = c)}><span class="material-symbols-rounded">{icon(c)}</span>{c}</button>{/each}
			</div>

			{#if loadingP}
				<div class="cards">{#each Array(8) as _}<div class="skel"></div>{/each}</div>
			{:else if shown.length === 0}
				<p class="empty">{products.length ? 'Tidak ada produk yang cocok dengan pencarianmu.' : 'Belum ada produk. Admin dapat menambahkannya di menu Admin.'}</p>
			{:else}
				<div class="cards">
					{#each shown as p (p.id)}{@render tile(p, false)}{/each}
				</div>
			{/if}

			<section class="steps" id="cara">
				<h2 class="sec">Cara belanja</h2>
				<ol>
					<li use:reveal><b>Pilih produk</b><span>Lihat detail dan keunggulannya, lalu klik Beli.</span></li>
					<li use:reveal><b>Masuk akun</b><span>Login atau daftar gratis jika belum punya akun.</span></li>
					<li use:reveal><b>Transfer & kirim bukti</b><span>Bayar ke rekening toko lalu unggah bukti transfer.</span></li>
					<li use:reveal><b>Unduh file</b><span>Setelah diverifikasi, file muncul di Pesanan saya.</span></li>
				</ol>
			</section>

			<!-- ================= PESANAN SAYA ================= -->
		{:else if view === 'orders'}
			<h2 class="ptitle">Pesanan saya</h2>
			{#if myOrders.length === 0}
				<p class="empty">Belum ada pesanan. Pilih produk di halaman Produk untuk mulai.</p>
			{/if}
			<ul class="olist">
				{#each myOrders as o (o.id)}
					<li class="ocard" use:reveal>
						<div class="othumb" class:ph={!o.products?.cover_url} style={o.products?.cover_url ? bg(o.products.cover_url) : `--h:${hue(o.product_id)}`}></div>
						<div class="omain">
							<b>{o.product_title}</b>
							<small>{fdate(o.created_at)} · {rp(o.amount)}</small>
							<span class="st {STATUS[o.status][1]}">{STATUS[o.status][0]}</span>
							{#if o.status === 'rejected'}<small class="bad">Bukti ditolak. Kirim ulang bukti pembayaran yang benar.</small>{/if}
						</div>
						<div class="oact">
							{#if o.status === 'pending_payment' || o.status === 'rejected'}
								<button class="solid" onclick={() => openCheckout(o)}>Bayar & kirim bukti</button>
							{:else if o.status === 'completed'}
								<button class="solid" onclick={() => downloadOrder(o)}>Unduh file</button>
							{:else}
								<small>Admin sedang memeriksa buktimu.</small>
							{/if}
						</div>
					</li>
				{/each}
			</ul>

			<!-- ================= ADMIN ================= -->
		{:else if view === 'admin' && isAdmin}
			<h2 class="ptitle">Panel admin</h2>
			<div class="stats">
				<div><small>Perlu diverifikasi</small><b use:count={waitingCount}>0</b></div>
				<div><small>Total pesanan</small><b use:count={orders.length}>0</b></div>
				<div><small>Pendapatan</small><b>{rp(revenue)}</b></div>
				<div><small>Produk aktif</small><b use:count={products.filter((p) => p.active).length}>0</b></div>
			</div>
			<div class="chips">
				<button class:on={adminTab === 'orders'} onclick={() => (adminTab = 'orders')}>Pesanan</button>
				<button class:on={adminTab === 'products'} onclick={() => (adminTab = 'products')}>Produk</button>
				<button class:on={adminTab === 'bank'} onclick={() => (adminTab = 'bank')}>Rekening</button>
			</div>

			{#if adminTab === 'orders'}
				<div class="chips fl">
					{#each [['all', 'Semua'], ['waiting_verification', 'Perlu verifikasi'], ['completed', 'Selesai'], ['rejected', 'Ditolak'], ['pending_payment', 'Belum bayar']] as f}
						<button class:on={orderFilter === f[0]} onclick={() => (orderFilter = f[0])}>{f[1]}</button>
					{/each}
				</div>
				{#if adminOrders.length === 0}<p class="empty">Tidak ada pesanan di filter ini.</p>{/if}
				<ul class="olist">
					{#each adminOrders as o (o.id)}
						<li class="ocard" use:reveal>
							<div class="omain">
								<b>{o.product_title}</b>
								<small>{o.shop_profiles?.email || 'user'} · {fdate(o.created_at)} · {rp(o.amount)}</small>
								<span class="st {STATUS[o.status][1]}">{STATUS[o.status][0]}</span>
							</div>
							<div class="oact">
								{#if o.proof_path}<button class="ghost" onclick={() => openSigned('proofs', o.proof_path)}>Lihat bukti</button>{/if}
								{#if o.status === 'waiting_verification'}
									<button class="solid" onclick={() => setStatus(o, 'completed')}>Setujui</button>
									<button class="ghost danger" onclick={() => setStatus(o, 'rejected')}>Tolak</button>
								{:else if o.status === 'completed'}
									<button class="ghost danger" onclick={() => setStatus(o, 'rejected')}>Batalkan akses</button>
								{/if}
							</div>
						</li>
					{/each}
				</ul>
			{:else if adminTab === 'products'}
				<div class="row"><button class="solid" onclick={() => editProduct(null)}>Tambah produk</button></div>
				<ul class="olist">
					{#each products as p (p.id)}
						<li class="ocard" use:reveal>
							<div class="othumb" class:ph={!cov(p)} style={cov(p) ? bg(cov(p)) : `--h:${hue(p.id)}`}></div>
							<div class="omain">
								<b>{p.title}</b>
								<small>{p.category} · {rp(p.price)} · {imgsOf(p).length} foto · {p.file_name || 'belum ada file'}</small>
								<span class="st {p.active ? 'ok' : 'warn'}">{p.active ? 'Tampil' : 'Disembunyikan'}</span>
							</div>
							<div class="oact">
								<button class="ghost" onclick={() => editProduct(p)}>Ubah</button>
								<button class="ghost danger" onclick={() => delProduct(p)}>Hapus</button>
							</div>
						</li>
					{/each}
				</ul>
			{:else}
				<form class="panel form" onsubmit={saveBank}>
					<p class="hint">Rekening ini ditampilkan ke pembeli saat pembayaran.</p>
					<div class="bkpick">
						{#each BANKS as b}
							<button type="button" class="ghost sm" class:sel={bank.bank_name.toLowerCase() === b[1].toLowerCase()} onclick={() => (bank.bank_name = b[1])}>{b[1]}</button>
						{/each}
					</div>
					<label>Nama bank / e-wallet
						<span class="withlogo">{@render bankLogo(bank.bank_name)}<input bind:value={bank.bank_name} placeholder="BCA" required /></span>
					</label>
					<label>Nomor rekening<input bind:value={bank.account_no} placeholder="1234567890" inputmode="numeric" required /></label>
					<label>Atas nama<input bind:value={bank.account_name} placeholder="Nama pemilik" required /></label>
					<label>Catatan untuk pembeli<input bind:value={bank.note} placeholder="Transfer sesuai nominal sampai digit terakhir" /></label>
					<button class="solid" type="submit">Simpan rekening</button>
				</form>
			{/if}
		{:else}
			<div class="denied"><h2>Akses ditolak</h2><p>Halaman ini hanya untuk admin.</p><button class="solid" onclick={() => (view = 'home')}>Kembali ke toko</button></div>
		{/if}
	</div>{/key}
	</main>

	<footer class="foot">
		<b>Pasar Digital</b>
		<span>File dikirim secara digital setelah pembayaran diverifikasi admin.</span>
	</footer>

	<!-- ================= DETAIL PRODUK ================= -->
	{#if detail}
		<div class="overlay" role="presentation" onclick={(e) => e.target === e.currentTarget && (detail = null)}>
			<div class="modal wide" role="dialog" aria-modal="true" aria-label={detail.title} style="--h:{hue(detail.id)}">
				<button class="x" onclick={() => (detail = null)} aria-label="Tutup"><span class="material-symbols-rounded">close</span></button>

				<div class="gwrap">
					<div class="gal" class:ph={!dImgs.length} ontouchstart={tStart} ontouchend={tEnd}>
						{#if dImgs.length}
							<div class="gbg" style={bg(dImgs[gIdx])}></div>
							<div class="gtrack" style="transform:translateX(-{gIdx * 100}%)">
								{#each dImgs as u, i}
									<div class="gslide"><img src={u} alt="{detail.title} foto {i + 1}" draggable="false" loading={i ? 'lazy' : 'eager'} /></div>
								{/each}
							</div>
							{#if dImgs.length > 1}
								<button class="gnav l" onclick={() => go(-1)} aria-label="Foto sebelumnya"><span class="material-symbols-rounded">chevron_left</span></button>
								<button class="gnav r" onclick={() => go(1)} aria-label="Foto berikutnya"><span class="material-symbols-rounded">chevron_right</span></button>
								<span class="gcount">{gIdx + 1} / {dImgs.length}</span>
								<div class="gdots">{#each dImgs as _, i}<button class:on={i === gIdx} onclick={() => (gIdx = i)} aria-label="Foto {i + 1}"></button>{/each}</div>
							{/if}
						{:else}
							<span class="material-symbols-rounded">{icon(detail.category)}</span>
						{/if}
					</div>
					{#if dImgs.length > 1}
						<div class="gthumbs">
							{#each dImgs as u, i}
								<button class:on={i === gIdx} onclick={() => (gIdx = i)} style={bg(u)} aria-label="Lihat foto {i + 1}"></button>
							{/each}
						</div>
					{/if}
				</div>

				<div class="dbody">
					<span class="cat">{detail.category}</span>
					<h2>{detail.title}</h2>
					<p class="desc">{detail.description}</p>
					{#if detail.features?.length}
						<ul class="feat">{#each detail.features as f, i}<li style="--i:{i}">{f}</li>{/each}</ul>
					{/if}
					<div class="buyrow">
						<b>{detail.price ? rp(detail.price) : 'Gratis'}{#if off(detail)}<s>{rp(detail.old_price)}</s>{/if}</b>
						{#if ownedIds.has(detail.id)}
							<button class="solid" onclick={() => { detail = null; view = 'orders'; }}>Buka di Pesanan saya</button>
						{:else}
							<button class="solid" use:magnet disabled={busy} onclick={() => buy(detail)}>Beli sekarang</button>
						{/if}
					</div>
					{#if !user}<small class="hint">Kamu perlu masuk dulu. Setelah login, klik Beli lagi untuk lanjut.</small>{/if}
				</div>
			</div>
		</div>
	{/if}

	<!-- ================= PEMBAYARAN ================= -->
	{#if checkout}
		<div class="overlay" role="presentation" onclick={(e) => e.target === e.currentTarget && (checkout = null)}>
			<div class="modal" role="dialog" aria-modal="true" aria-label="Pembayaran">
				<button class="x" onclick={() => (checkout = null)} aria-label="Tutup"><span class="material-symbols-rounded">close</span></button>
				<h2>Pembayaran</h2>
				<p class="desc">{checkout.product_title}</p>
				<div class="pay">
					<small>Total transfer</small>
					<b class="amt">{rp(checkout.amount)}</b>
					<hr />
					{#if bank.account_no}
						<div class="bk">
							{@render bankLogo(bank.bank_name)}
							<div><b>{bank.bank_name}</b><small>a.n. {bank.account_name}</small></div>
						</div>
						<div class="acc"><b>{bank.account_no}</b><button class="ghost sm" onclick={() => copy(bank.account_no)}>Salin</button></div>
						{#if bank.note}<small>{bank.note}</small>{/if}
					{:else}
						<small class="bad">Admin belum mengisi rekening. Hubungi admin.</small>
					{/if}
				</div>
				<label class="upl">Unggah bukti transfer (gambar atau PDF, maks 5 MB)
					<input type="file" accept="image/*,application/pdf" onchange={(e) => pickProof(e.currentTarget.files?.[0])} />
				</label>
				{#if proofUrl}<img class="proofimg" src={proofUrl} alt="Pratinjau bukti transfer" />{:else if proofFile}<small class="hint">{proofFile.name}</small>{/if}
				<button class="solid full" disabled={busy || !proofFile} onclick={sendProof}>{busy ? 'Mengirim…' : 'Kirim bukti pembayaran'}</button>
				<small class="hint">Setelah admin menyetujui, tombol Unduh file muncul di Pesanan saya.</small>
			</div>
		</div>
	{/if}

	<!-- ================= LOGIN / DAFTAR ================= -->
	{#if showAuth}
		<div class="overlay" role="presentation" onclick={(e) => e.target === e.currentTarget && (showAuth = false)}>
			<div class="modal slim" role="dialog" aria-modal="true" aria-label="Masuk">
				<button class="x" onclick={() => (showAuth = false)} aria-label="Tutup"><span class="material-symbols-rounded">close</span></button>
				<div class="tabs">
					<button class:on={authMode === 'login'} onclick={() => (authMode = 'login')}>Masuk</button>
					<button class:on={authMode === 'register'} onclick={() => (authMode = 'register')}>Daftar</button>
				</div>
				<h2>{authMode === 'login' ? 'Masuk untuk membeli' : 'Buat akun baru'}</h2>
				{#if authErr}<p class="alert bad" role="alert">{authErr}</p>{/if}
				{#if authOk}<p class="alert ok" role="status">{authOk}</p>{/if}
				<form class="form" onsubmit={submitAuth}>
					<label>Email<input type="email" required autocomplete="email" bind:value={email} placeholder="email@contoh.com" /></label>
					<label>Kata sandi<input type="password" required minlength="6" autocomplete={authMode === 'login' ? 'current-password' : 'new-password'} bind:value={pass} placeholder="Minimal 6 karakter" /></label>
					<button class="solid full" disabled={busy}>{busy ? 'Memproses…' : authMode === 'login' ? 'Masuk' : 'Buat akun'}</button>
				</form>
			</div>
		</div>
	{/if}

	<!-- ================= FORM PRODUK (ADMIN) ================= -->
	{#if editing}
		<div class="overlay" role="presentation" onclick={(e) => e.target === e.currentTarget && closeEditor()}>
			<div class="modal" role="dialog" aria-modal="true" aria-label="Form produk">
				<button class="x" onclick={closeEditor} aria-label="Tutup"><span class="material-symbols-rounded">close</span></button>
				<h2>{editing.id ? 'Ubah produk' : 'Produk baru'}</h2>
				<form class="form" onsubmit={saveProduct}>
					<label>Nama produk<input required bind:value={editing.title} /></label>
					<label>Deskripsi<textarea rows="3" bind:value={editing.description}></textarea></label>
					<div class="two">
						<label>Harga (Rp)<input type="number" min="0" required bind:value={editing.price} /></label>
						<label>Kategori<input bind:value={editing.category} placeholder="Template, Ebook, Preset…" /></label>
					</div>
					<label>Keunggulan (satu per baris)<textarea rows="4" bind:value={editing.featuresText} placeholder={'Lisensi pemakaian pribadi\nUpdate gratis\nFormat Figma & PDF'}></textarea></label>

					<div class="field">
						<span class="fl">Foto produk ({gal.length}/{MAX_IMG}) · foto pertama jadi sampul</span>
						<label class="drop" ondragover={(e) => e.preventDefault()} ondrop={(e) => { e.preventDefault(); addFiles(e.dataTransfer.files); }}>
							<span class="material-symbols-rounded">add_photo_alternate</span>
							<b>Pilih atau tarik foto ke sini</b>
							<small>Bisa pilih banyak sekaligus. JPG, PNG, WebP, maks 5 MB per foto.</small>
							<input type="file" accept="image/*" multiple hidden onchange={(e) => { const el = e.currentTarget; addFiles(el.files); el.value = ''; }} />
						</label>
						{#if gal.length}
							<ul class="gedit">
								{#each gal as g, i (g.key)}
									<li>
										<img src={g.url} alt="Foto {i + 1}" />
										{#if i === 0}<em>Sampul</em>{/if}
										<div class="tools">
											<button type="button" onclick={() => moveImg(i, -1)} disabled={i === 0} aria-label="Geser ke kiri"><span class="material-symbols-rounded">arrow_back</span></button>
											<button type="button" onclick={() => moveImg(i, 1)} disabled={i === gal.length - 1} aria-label="Geser ke kanan"><span class="material-symbols-rounded">arrow_forward</span></button>
											<button type="button" class="del" onclick={() => dropImg(i)} aria-label="Hapus foto"><span class="material-symbols-rounded">delete</span></button>
										</div>
									</li>
								{/each}
							</ul>
						{/if}
					</div>

					<label>File produk (ZIP / file lain) {editing.file_name ? `· saat ini: ${editing.file_name}` : ''}
						<input type="file" onchange={(e) => (zipFile = e.currentTarget.files?.[0] || null)} />
					</label>
					<label>Harga coret / sebelum diskon (opsional)<input type="number" min="0" bind:value={editing.old_price} /></label>
					<label class="chk"><input type="checkbox" bind:checked={editing.featured} /> Tampilkan di "Terlaris" (paling atas)</label>
					<label class="chk"><input type="checkbox" bind:checked={editing.active} /> Tampilkan di toko</label>
					<button class="solid full" disabled={busy}>{busy ? 'Menyimpan…' : 'Simpan produk'}</button>
				</form>
			</div>
		</div>
	{/if}

	{#if splash}<div class="boot" class:out={ready}><div class="bootmark"><span class="mark">P</span><i></i></div><small>Memuat toko…</small></div>{/if}
	<button class="totop" class:show={showTop} onclick={() => window.scrollTo({ top: 0, behavior: 'smooth' })} aria-label="Kembali ke atas"><span class="material-symbols-rounded">arrow_upward</span></button>
	{#if toast}<div class="toast" role="status">{toast}</div>{/if}
</div>

<style>
	:global(html), :global(body) { margin: 0 !important; padding: 0 !important; }
	:global(body) { display: block !important; place-items: initial !important; min-width: 0 !important; text-align: left !important; }
	:global(#app) { width: 100% !important; max-width: none !important; margin: 0 !important; padding: 0 !important; text-align: left !important; }
	:global(*), :global(*::before), :global(*::after) { box-sizing: border-box; }

	.app {
		--ink: #11162b; --ink2: #262d4d; --mist: #f3f4f8; --card: #fff; --line: #e3e6f0;
		--mut: #566080; --ac: #2f5bff; --ac-soft: #e8edff; --coral: #ff5a4d; --gold: #ffc247;
		--ok: #0f9d72; --bad: #d62f4b; --warn: #b36b00; --info: #2f5bff;
		--serif: 'Fraunces', Georgia, serif;
		position: relative; min-height: 100dvh; display: flex; flex-direction: column; color: var(--ink); background: var(--mist);
		font: 15px/1.55 'Plus Jakarta Sans', system-ui, sans-serif; -webkit-font-smoothing: antialiased;
	}
	h1, h2 { font-family: var(--serif); font-weight: 600; margin: 0; letter-spacing: -0.02em; }
	h3 { margin: 0; font-weight: 700; letter-spacing: -0.01em; }
	button, input, select, textarea { font: inherit; color: inherit; }
	button { cursor: pointer; }
	:focus-visible { outline: 3px solid color-mix(in srgb, var(--ac) 60%, white); outline-offset: 2px; }
	small { color: var(--mut); }
	b { font-weight: 700; }
	main, .foot { position: relative; z-index: 1; }

	/* ===== HEADER ===== */
	.bar {
		position: sticky; top: 0; z-index: 20; display: flex; align-items: center; gap: 20px; flex-wrap: wrap;
		padding: 12px clamp(16px, 3vw, 56px); background: rgba(255, 255, 255, 0.88); backdrop-filter: blur(14px);
		border-bottom: 1px solid var(--line); transition: box-shadow 0.3s;
	}
	.bar.stuck { box-shadow: 0 12px 30px -20px rgba(17, 22, 43, 0.5); }
	.brand { display: flex; align-items: center; gap: 10px; border: 0; background: none; padding: 0; font: 800 1.1rem 'Plus Jakarta Sans', sans-serif; letter-spacing: -0.02em; }
	.mark { width: 34px; height: 34px; display: grid; place-items: center; background: var(--ink); color: var(--gold); border-radius: 11px 11px 11px 3px; font: 600 1.15rem var(--serif); }
	.bar nav { display: flex; gap: 2px; flex: 1; }
	.bar nav button { border: 0; background: none; padding: 8px 14px; border-radius: 10px; font-weight: 600; font-size: 0.9rem; color: var(--mut); }
	.bar nav button:hover { color: var(--ink); background: var(--mist); }
	.bar nav button.on { color: var(--ac); background: var(--ac-soft); }
	.badge { margin-left: 6px; background: var(--coral); color: #fff; border-radius: 99px; padding: 0 7px; font-size: 0.72rem; }
	.who { display: flex; align-items: center; gap: 8px; min-width: 0; }
	.mail { display: flex; align-items: center; gap: 8px; min-width: 0; font-size: 0.85rem; color: var(--mut); }
	.mt { max-width: 200px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
	.role { flex: none; font-style: normal; background: var(--ink); color: var(--gold); padding: 2px 9px; border-radius: 99px; font-size: 0.7rem; font-weight: 700; }
	.prog { position: absolute; left: 0; right: 0; bottom: -1px; height: 3px; transform-origin: left; background: linear-gradient(90deg, var(--ac), var(--coral), var(--gold)); pointer-events: none; }

	main { width: 100%; padding: 24px clamp(16px, 3vw, 56px) 64px; flex: 1; }
	.page { animation: pageIn 0.5s cubic-bezier(0.2, 0.8, 0.2, 1) both; }
	@keyframes pageIn { from { opacity: 0; translate: 0 14px; } }

	/* ===== BUTTON ===== */
	.solid { position: relative; overflow: hidden; border: 0; background: var(--ac); color: #fff; padding: 10px 18px; border-radius: 12px; font-weight: 700; box-shadow: 0 6px 16px -6px color-mix(in srgb, var(--ac) 70%, transparent); transition: transform 0.12s, filter 0.15s, translate 0.25s cubic-bezier(0.2, 0.8, 0.2, 1); }
	.solid:hover:not(:disabled) { filter: brightness(1.08); }
	.solid:active:not(:disabled) { transform: scale(0.98); }
	.solid:disabled { opacity: 0.5; cursor: not-allowed; box-shadow: none; }
	.solid::after { content: ''; position: absolute; inset: 0; background: linear-gradient(105deg, transparent 35%, rgba(255, 255, 255, 0.45) 50%, transparent 65%); translate: -120% 0; transition: translate 0.6s; pointer-events: none; }
	.solid:hover:not(:disabled)::after { translate: 120% 0; }
	.ghost { position: relative; overflow: hidden; border: 1px solid var(--line); background: #fff; color: var(--ink); padding: 9px 14px; border-radius: 12px; font-weight: 600; font-size: 0.9rem; }
	.ghost:hover { border-color: var(--ac); color: var(--ac); }
	.ghost.danger { color: var(--bad); }
	.ghost.danger:hover { border-color: var(--bad); }
	.ghost.sel { border-color: var(--ac); background: var(--ac-soft); color: var(--ac); }
	.sm { padding: 5px 10px; font-size: 0.8rem; }
	.full { width: 100%; }

	/* ===== HERO ===== */
	.hero {
		--px: 0; --py: 0; --hx: 70%; --hy: 30%;
		position: relative; overflow: hidden; display: grid; grid-template-columns: minmax(0, 1.1fr) minmax(0, 0.9fr); gap: 28px; align-items: center;
		padding: clamp(26px, 5vw, 60px); border-radius: 32px; color: #fff;
		background: radial-gradient(620px 320px at 88% -10%, rgba(47, 91, 255, 0.6), transparent 62%), radial-gradient(520px 320px at -5% 110%, rgba(255, 90, 77, 0.3), transparent 60%), var(--ink);
	}
	.hero::before { content: ''; position: absolute; inset: 0; background: radial-gradient(420px circle at var(--hx) var(--hy), rgba(130, 160, 255, 0.28), transparent 60%); pointer-events: none; }
	.orb { position: absolute; border-radius: 50%; filter: blur(60px); pointer-events: none; will-change: transform; }
	.o1 { width: 340px; height: 340px; right: -60px; top: -90px; background: rgba(47, 91, 255, 0.55); animation: orb1 14s ease-in-out infinite alternate; }
	.o2 { width: 300px; height: 300px; left: 32%; bottom: -150px; background: rgba(255, 90, 77, 0.38); animation: orb2 17s ease-in-out infinite alternate; }
	@keyframes orb1 { to { transform: translate(-100px, 80px) scale(1.2); } }
	@keyframes orb2 { to { transform: translate(120px, -50px) scale(1.15); } }
	.hl { display: grid; gap: 18px; justify-items: start; position: relative; z-index: 1; }
	.hl > * { animation: up 0.7s cubic-bezier(0.2, 0.8, 0.2, 1) both; }
	.hl > :nth-child(2) { animation-delay: 0.4s; } .hl > :nth-child(3) { animation-delay: 0.5s; }
	.hl > :nth-child(4) { animation-delay: 0.6s; } .hl > :nth-child(5) { animation-delay: 0.7s; }
	.hl > h1 { animation: none; }
	@keyframes up { from { opacity: 0; transform: translateY(16px); } }
	.hero h1 { font-size: clamp(2rem, 4.3vw, 3.4rem); line-height: 1.08; max-width: 16ch; }
	.w { display: inline-block; animation: wordUp 0.8s cubic-bezier(0.2, 0.8, 0.2, 1) both; animation-delay: calc(var(--i) * 70ms + 80ms); }
	@keyframes wordUp { from { opacity: 0; transform: translateY(0.5em) rotate(2deg); filter: blur(6px); } }
	.hero p { margin: 0; color: #c6cdee; max-width: 46ch; font-size: 1.02rem; }
	.cta { display: flex; gap: 10px; flex-wrap: wrap; }
	.ghostd { border: 1px solid rgba(255, 255, 255, 0.28); background: rgba(255, 255, 255, 0.08); color: #fff; padding: 10px 18px; border-radius: 12px; font-weight: 600; backdrop-filter: blur(6px); transition: background 0.2s; }
	.ghostd:hover { background: rgba(255, 255, 255, 0.18); }
	.searchbox { display: flex; align-items: center; gap: 10px; width: min(480px, 100%); padding: 0 16px; height: 54px; background: #fff; color: var(--mut); border-radius: 16px; box-shadow: 0 14px 34px -14px rgba(0, 0, 0, 0.5); }
	.searchbox input { flex: 1; min-width: 0; border: 0; outline: 0; background: none; color: var(--ink); height: 100%; }
	.searchbox:focus-within { box-shadow: 0 0 0 4px rgba(47, 91, 255, 0.45); }
	.trust { list-style: none; margin: 0; padding: 0; display: flex; gap: 8px 18px; flex-wrap: wrap; font-size: 0.84rem; color: #d3d9f4; }
	.trust li::before { content: ''; display: inline-block; width: 7px; height: 7px; border-radius: 50%; background: var(--gold); margin-right: 8px; }
	.trust b { color: var(--gold); font-variant-numeric: tabular-nums; }
	.hr { position: relative; height: 330px; transform: translate(calc(var(--px) * 16px), calc(var(--py) * 12px)); transition: transform 0.3s ease-out; }
	.hcard { position: absolute; width: 46%; padding: 8px 8px 12px; text-align: left; border: 0; border-radius: 20px; background: #fff; color: var(--ink); display: grid; gap: 2px; box-shadow: 0 24px 50px -18px rgba(0, 0, 0, 0.6); transition: transform 0.25s; animation: bob 6s ease-in-out infinite; }
	.hcard b { padding: 6px 6px 0; font-size: 0.9rem; line-height: 1.25; display: -webkit-box; -webkit-line-clamp: 2; line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; }
	.hcard small { padding: 0 6px; font-weight: 700; color: var(--ac); }
	.hcov { height: 112px; border-radius: 14px; background-size: cover; background-position: center; }
	.hcov.ph span { font-size: 2.6rem; }
	.hcard.c0 { left: 0; top: 14px; transform: rotate(-4deg); }
	.hcard.c1 { right: 0; top: 0; transform: rotate(3.5deg); animation-delay: -2s; }
	.hcard.c2 { left: 24%; bottom: 0; transform: rotate(-1deg); z-index: 2; animation-delay: -4s; }
	.hcard:hover { transform: rotate(0) translateY(-6px); z-index: 3; }
	@keyframes bob { 50% { translate: 0 -11px; } }

	/* ticker */
	.ticker { overflow: hidden; margin: 22px 0 0; -webkit-mask-image: linear-gradient(90deg, transparent, #000 7%, #000 93%, transparent); mask-image: linear-gradient(90deg, transparent, #000 7%, #000 93%, transparent); }
	.track { display: flex; gap: 10px; width: max-content; animation: marq 55s linear infinite; }
	.ticker:hover .track { animation-play-state: paused; }
	.track span { padding: 8px 16px; border-radius: 99px; background: #fff; border: 1px solid var(--line); white-space: nowrap; font-weight: 600; font-size: 0.85rem; color: var(--mut); }
	@keyframes marq { to { transform: translateX(-50%); } }

	/* ===== SECTION & FILTER ===== */
	.sec { font-size: clamp(1.4rem, 2.6vw, 1.8rem); margin: 40px 0 16px; scroll-margin-top: 90px; }
	.steps { scroll-margin-top: 90px; }
	.chips { display: flex; gap: 8px; flex-wrap: wrap; align-items: flex-start; margin-bottom: 18px; }
	.chips button { position: relative; overflow: hidden; flex: none; display: inline-flex; align-items: center; gap: 6px; height: auto; border: 1px solid var(--line); background: #fff; padding: 7px 15px; border-radius: 99px; color: var(--mut); font-weight: 600; font-size: 0.88rem; line-height: 1.4; transition: all 0.15s; }
	.chips button:hover { border-color: var(--ac); color: var(--ac); }
	.chips button.on { background: var(--ink); border-color: var(--ink); color: #fff; }
	.chips.fl button { font-size: 0.8rem; padding: 4px 12px; }
	.chips .material-symbols-rounded { font-size: 18px; }
	.empty { color: var(--mut); padding: 36px 0; text-align: center; }
	.denied { max-width: 420px; margin: 60px auto; text-align: center; display: grid; gap: 12px; justify-items: center; background: #fff; border: 1px solid var(--line); border-radius: 24px; padding: 36px; }
	.denied p { margin: 0; color: var(--mut); }

	/* ===== KARTU PRODUK ===== */
	.cards { display: grid; grid-template-columns: repeat(auto-fill, minmax(250px, 1fr)); gap: 22px; }
	.card { position: relative; display: flex; flex-direction: column; text-align: left; padding: 0; min-width: 0; color: var(--ink); border: 1px solid var(--line); border-radius: 22px; background: var(--card); overflow: hidden; transform: perspective(900px) rotateX(var(--rx, 0deg)) rotateY(var(--ry, 0deg)); }
	.card:hover { transform: perspective(900px) rotateX(var(--rx, 0deg)) rotateY(var(--ry, 0deg)) translateY(-6px); box-shadow: 0 22px 44px -20px rgba(17, 22, 43, 0.4); border-color: #cdd3ea; }
	.card::after { content: ''; position: absolute; inset: 0; border-radius: inherit; pointer-events: none; opacity: 0; transition: opacity 0.25s; background: radial-gradient(280px circle at var(--mx, 50%) var(--my, 50%), rgba(255, 255, 255, 0.5), transparent 62%); mix-blend-mode: soft-light; }
	.card:hover::after { opacity: 1; }
	.card, .steps li, .ocard { transition: opacity 0.7s cubic-bezier(0.2, 0.8, 0.2, 1), translate 0.7s cubic-bezier(0.2, 0.8, 0.2, 1), transform 0.25s ease-out, box-shadow 0.25s, border-color 0.25s; transition-delay: var(--d, 0ms), var(--d, 0ms), 0s, 0s, 0s; }
	.cover { aspect-ratio: 16 / 10; position: relative; overflow: hidden; background-size: cover; background-position: center; }
	.ph { position: relative; overflow: hidden; background: linear-gradient(135deg, hsl(var(--h, 248) 78% 58%), hsl(calc(var(--h, 248) + 50) 82% 50%)); background-size: 170% 170%; animation: gshift 10s ease infinite; display: grid; place-items: center; align-content: center; gap: 8px; color: #fff; text-align: center; padding: 14px; }
	.ph::before, .ph::after { content: ''; position: absolute; border-radius: 50%; background: rgba(255, 255, 255, 0.13); }
	.ph::before { width: 150px; height: 150px; left: -40px; bottom: -60px; animation: drift 9s ease-in-out infinite alternate; }
	.ph::after { width: 210px; height: 210px; right: -70px; top: -90px; animation: drift 12s ease-in-out -4s infinite alternate-reverse; }
	@keyframes gshift { 50% { background-position: 100% 100%; } }
	@keyframes drift { to { transform: translate(28px, -18px) scale(1.15); } }
	.ph span, .ph em { position: relative; z-index: 1; }
	.ph span { font-size: 3.4rem; line-height: 1; filter: drop-shadow(0 8px 12px rgba(0, 0, 0, 0.25)); transition: transform 0.4s cubic-bezier(0.3, 1.6, 0.5, 1); }
	.ph em { font: 700 0.92rem 'Plus Jakarta Sans', sans-serif; font-style: normal; max-width: 20ch; text-shadow: 0 1px 8px rgba(0, 0, 0, 0.25); }
	.card:hover .ph span, .hcard:hover .ph span { transform: scale(1.18) rotate(-7deg); }
	.disc, .own, .more { position: absolute; z-index: 2; top: 12px; font-style: normal; font-weight: 800; font-size: 0.74rem; padding: 4px 10px; border-radius: 99px; }
	.disc { right: 12px; background: var(--coral); color: #fff; }
	.own { left: 12px; font-size: 0.72rem; background: #fff; color: var(--ok); }
	.more { right: 12px; top: auto; bottom: 12px; display: inline-flex; align-items: center; gap: 4px; background: rgba(17, 22, 43, 0.72); color: #fff; backdrop-filter: blur(6px); }
	.more .material-symbols-rounded { font-size: 15px; }
	.cbody { padding: 16px 18px 18px; display: grid; gap: 6px; flex: 1; align-content: start; min-width: 0; }
	.cbody small { font-weight: 600; font-size: 0.78rem; color: var(--ac); }
	.cbody h3 { font-size: 1.04rem; line-height: 1.3; overflow-wrap: anywhere; }
	.cbody p { margin: 0; color: var(--mut); font-size: 0.86rem; display: -webkit-box; -webkit-line-clamp: 2; line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; }
	.cfoot { display: flex; justify-content: space-between; align-items: center; gap: 8px; margin-top: 10px; padding-top: 12px; border-top: 1px solid var(--line); }
	.cfoot b { font-size: 1.08rem; font-weight: 800; letter-spacing: -0.01em; }
	.cfoot b s { display: block; margin: 0; }
	.go { flex: none; padding: 6px 14px; border-radius: 99px; background: var(--ac-soft); color: var(--ac); font-size: 0.8rem; font-weight: 700; }
	.card:hover .go { background: var(--ac); color: #fff; }
	s { color: var(--mut); font-weight: 400; font-size: 0.8rem; margin-left: 6px; }
	.rail { display: grid; grid-auto-flow: column; grid-auto-columns: minmax(270px, 1fr); gap: 22px; overflow-x: auto; overflow-y: hidden; padding: 14px 4px 22px; margin: -10px -4px 0; scroll-snap-type: x proximity; scrollbar-width: thin; }
	.rail .card { scroll-snap-align: start; }
	.card.big .cover { aspect-ratio: 4 / 3; }
	.card.big::before { content: ''; position: absolute; inset: 0; border-radius: inherit; padding: 2px; background: linear-gradient(120deg, var(--ac), var(--coral), var(--gold), var(--ac)); background-size: 300% 100%; animation: bshift 3s linear infinite; -webkit-mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0); -webkit-mask-composite: xor; mask-composite: exclude; opacity: 0; transition: opacity 0.3s; pointer-events: none; z-index: 3; }
	.card.big:hover::before { opacity: 1; }
	@keyframes bshift { to { background-position: 300% 0; } }

	/* muncul saat scroll: kelas .rv/.in ditambah lewat JS, wajib :global */
	.app :global(.rv) { opacity: 0; translate: 0 30px; }
	.app :global(.rv.in) { opacity: 1; translate: 0 0; }
	.cards .card:nth-child(4n + 2), .rail .card:nth-child(4n + 2) { --d: 70ms; }
	.cards .card:nth-child(4n + 3), .rail .card:nth-child(4n + 3) { --d: 140ms; }
	.cards .card:nth-child(4n + 4), .rail .card:nth-child(4n + 4) { --d: 210ms; }
	.steps li:nth-child(2) { --d: 90ms; } .steps li:nth-child(3) { --d: 180ms; } .steps li:nth-child(4) { --d: 270ms; }

	/* ===== CARA BELANJA ===== */
	.steps ol { list-style: none; margin: 0; padding: 0; display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: 16px; counter-reset: s; }
	.steps li { counter-increment: s; background: #fff; border: 1px solid var(--line); border-radius: 20px; padding: 20px; display: grid; gap: 6px; }
	.steps li::before { content: counter(s); width: 34px; height: 34px; border-radius: 50%; display: grid; place-items: center; background: var(--ink); color: var(--gold); font: 600 1rem var(--serif); margin-bottom: 6px; }
	.steps li:hover { transform: translateY(-5px); border-color: var(--ac); }
	.steps span { color: var(--mut); font-size: 0.88rem; }

	/* ===== LIST (pesanan, admin) ===== */
	.ptitle { font-size: clamp(1.6rem, 3vw, 2.1rem); margin-bottom: 20px; }
	.olist { list-style: none; margin: 0; padding: 0; display: grid; gap: 12px; }
	.ocard { display: flex; align-items: center; gap: 16px; flex-wrap: wrap; padding: 14px 18px; background: #fff; border: 1px solid var(--line); border-radius: 18px; }
	.ocard:hover { border-color: #cdd3ea; box-shadow: 0 14px 30px -20px rgba(17, 22, 43, 0.4); }
	.othumb { width: 62px; height: 62px; border-radius: 14px; flex: none; background-size: cover; background-position: center; }
	.othumb.ph { padding: 0; }
	.othumb.ph::before, .othumb.ph::after { display: none; }
	.omain { flex: 1; min-width: 220px; display: grid; gap: 3px; justify-items: start; }
	.oact { display: flex; gap: 8px; flex-wrap: wrap; align-items: center; }
	.st { font-size: 0.74rem; font-weight: 700; padding: 3px 11px; border-radius: 99px; background: color-mix(in srgb, currentColor 12%, white); }
	.st.ok, .alert.ok { color: var(--ok); } .st.bad, .bad { color: var(--bad); }
	.st.warn { color: var(--warn); } .st.info { color: var(--info); }
	.stats { display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 14px; margin-bottom: 22px; }
	.stats div { background: #fff; border: 1px solid var(--line); border-radius: 18px; padding: 16px 20px; display: grid; gap: 2px; }
	.stats b { font: 600 1.7rem var(--serif); overflow-wrap: anywhere; letter-spacing: -0.01em; }
	.row { margin-bottom: 14px; }

	/* ===== MODAL ===== */
	.overlay { position: fixed; inset: 0; z-index: 50; background: rgba(17, 22, 43, 0.6); backdrop-filter: blur(5px); display: grid; place-items: center; padding: 16px; overflow: auto; overscroll-behavior: contain; animation: fade 0.22s both; }
	@keyframes fade { from { opacity: 0; } }
	.modal { position: relative; width: min(500px, 100%); max-height: calc(100dvh - 32px); overflow: auto; overscroll-behavior: contain; background: #fff; color: var(--ink); border-radius: 26px; padding: 28px; display: grid; gap: 14px; align-content: start; box-shadow: 0 40px 80px -30px rgba(0, 0, 0, 0.55); animation: pop 0.22s ease both; }
	.modal.slim { width: min(420px, 100%); }
	.modal.wide { width: min(940px, 100%); grid-template-columns: minmax(0, 1.05fr) minmax(0, 1fr); padding: 0; gap: 0; overflow: hidden; max-height: min(680px, calc(100dvh - 32px)); align-content: stretch; }
	@keyframes pop { from { opacity: 0; transform: translateY(14px) scale(0.98); } to { opacity: 1; transform: none; } }
	@keyframes sheet { from { transform: translateY(100%); } to { transform: none; } }
	.modal h2 { font-size: 1.55rem; line-height: 1.2; padding-right: 36px; color: var(--ink); }
	.modal .desc { color: #3d4666; }
	.modal small { color: var(--mut); }
	.modal small.bad { color: var(--bad); }
	.x { position: absolute; top: 14px; right: 14px; z-index: 6; width: 36px; height: 36px; padding: 0; display: grid; place-items: center; border-radius: 50%; border: 0; background: var(--mist); color: var(--ink); }
	.x:hover { background: var(--ink); color: #fff; }
	.modal.wide .x { background: rgba(255, 255, 255, 0.94); box-shadow: 0 2px 10px rgba(0, 0, 0, 0.2); }
	.x .material-symbols-rounded { font-size: 20px; }

	/* galeri */
	.gwrap { display: flex; flex-direction: column; gap: 10px; min-width: 0; background: #e9ecf6; padding-bottom: 0; }
	.gal { position: relative; overflow: hidden; width: 100%; aspect-ratio: 4 / 3; background: #dfe3f1; touch-action: pan-y; user-select: none; }
	.gal.ph { aspect-ratio: auto; flex: 1; min-height: 260px; }
	.gal.ph span { font-size: 6rem; }
	.gbg { position: absolute; inset: -24px; background-size: cover; background-position: center; filter: blur(26px) saturate(1.1); opacity: 0.85; transition: background-image 0.3s; }
	.gtrack { position: relative; display: flex; height: 100%; transition: transform 0.45s cubic-bezier(0.2, 0.8, 0.2, 1); }
	.gslide { flex: 0 0 100%; height: 100%; display: grid; place-items: center; }
	.gslide img { width: 100%; height: 100%; object-fit: contain; display: block; pointer-events: none; }
	.gnav { position: absolute; top: 50%; translate: 0 -50%; z-index: 4; width: 40px; height: 40px; padding: 0; display: grid; place-items: center; border: 0; border-radius: 50%; background: rgba(255, 255, 255, 0.94); color: var(--ink); box-shadow: 0 6px 16px -4px rgba(0, 0, 0, 0.35); transition: background 0.15s, color 0.15s, scale 0.15s; }
	.gnav:hover { background: var(--ac); color: #fff; scale: 1.08; }
	.gnav.l { left: 12px; } .gnav.r { right: 12px; }
	.gcount { position: absolute; z-index: 4; left: 12px; bottom: 12px; padding: 3px 10px; border-radius: 99px; background: rgba(17, 22, 43, 0.75); color: #fff; font-size: 0.74rem; font-weight: 700; }
	.gdots { position: absolute; z-index: 4; left: 0; right: 0; bottom: 12px; display: flex; justify-content: center; gap: 6px; pointer-events: none; }
	.gdots button { pointer-events: auto; width: 8px; height: 8px; padding: 0; border: 0; border-radius: 99px; background: rgba(255, 255, 255, 0.7); box-shadow: 0 1px 4px rgba(0, 0, 0, 0.35); transition: width 0.25s, background 0.25s; }
	.gdots button.on { width: 22px; background: #fff; }
	.gthumbs { display: flex; gap: 8px; padding: 0 12px 12px; overflow-x: auto; scrollbar-width: thin; }
	.gthumbs button { flex: none; width: 62px; height: 48px; padding: 0; border: 2px solid transparent; border-radius: 10px; background-size: cover; background-position: center; opacity: 0.65; transition: opacity 0.2s, border-color 0.2s; }
	.gthumbs button:hover { opacity: 1; }
	.gthumbs button.on { opacity: 1; border-color: var(--ac); }

	.dbody { --pd: 30px; min-width: 0; padding: 32px var(--pd) 0; display: grid; gap: 12px; align-content: start; overflow: auto; overscroll-behavior: contain; max-height: min(680px, calc(100dvh - 32px)); }
	.cat { justify-self: start; padding: 3px 12px; border-radius: 99px; background: var(--ac-soft); color: var(--ac); font-size: 0.78rem; font-weight: 700; }
	.dbody h2 { font-size: clamp(1.4rem, 3vw, 1.8rem); }
	.desc { margin: 0; color: #3d4666; white-space: pre-line; overflow-wrap: anywhere; }
	.feat { margin: 4px 0 0; padding: 0; list-style: none; display: grid; gap: 8px; }
	.feat li { font-size: 0.92rem; color: var(--ink2); animation: up 0.5s cubic-bezier(0.2, 0.8, 0.2, 1) both; animation-delay: calc(var(--i, 0) * 70ms + 160ms); }
	.feat li::before { content: 'check'; font-family: 'Material Symbols Rounded'; font-feature-settings: 'liga'; display: inline-grid; place-items: center; width: 20px; height: 20px; margin-right: 10px; border-radius: 50%; background: color-mix(in srgb, var(--ok) 14%, white); color: var(--ok); font-size: 15px; font-weight: normal; vertical-align: middle; }
	.buyrow { position: sticky; bottom: 0; z-index: 2; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px 12px; margin: 10px calc(var(--pd) * -1) 0; padding: 14px var(--pd); background: #fff; border-top: 1px solid var(--line); }
	.buyrow b { font: 600 1.7rem var(--serif); letter-spacing: -0.01em; color: var(--ink); }
	.dbody > .hint { padding-bottom: 20px; }
	.hint { color: var(--mut); font-size: 0.82rem; }

	/* pembayaran */
	.pay { background: var(--mist); border-radius: 18px; padding: 18px; display: grid; gap: 6px; }
	.pay hr { width: 100%; border: 0; border-top: 1px dashed #c3c9e0; margin: 8px 0; }
	.amt { font: 600 2rem var(--serif); color: var(--ink); overflow-wrap: anywhere; }
	.bk { display: flex; align-items: center; gap: 12px; }
	.bk > div { display: grid; line-height: 1.3; }
	.bk b { font-size: 1rem; color: var(--ink); }
	.bl { flex: none; width: 76px; height: 32px; display: block; border-radius: 8px; }
	.bl.gen { display: grid; place-items: center; width: 44px; height: 44px; background: var(--ac-soft); color: var(--ac); font-size: 24px; }
	.acc { display: flex; align-items: center; justify-content: space-between; gap: 10px; flex-wrap: wrap; margin-top: 4px; }
	.acc b { font-size: 1.35rem; letter-spacing: 0.05em; color: var(--ink); overflow-wrap: anywhere; }
	.proofimg { width: 100%; max-height: 200px; object-fit: contain; border-radius: 14px; background: var(--mist); border: 1px solid var(--line); }
	.tabs { display: grid; grid-template-columns: 1fr 1fr; background: var(--mist); padding: 4px; border-radius: 14px; }
	.tabs button { position: relative; overflow: hidden; border: 0; background: none; padding: 9px; border-radius: 10px; font-weight: 700; color: var(--mut); }
	.tabs button.on { background: #fff; color: var(--ink); box-shadow: 0 2px 8px rgba(17, 22, 43, 0.1); }
	.alert { margin: 0; padding: 10px 14px; border-radius: 12px; font-size: 0.86rem; background: var(--mist); }

	/* ===== FORM ===== */
	.form { display: grid; gap: 14px; }
	.panel { background: #fff; border: 1px solid var(--line); border-radius: 22px; padding: 24px; max-width: 520px; }
	label { display: grid; gap: 6px; font-size: 0.84rem; color: var(--ink2); font-weight: 600; }
	input:not([type='checkbox']):not([type='file']):not([type='search']), textarea, select { width: 100%; padding: 11px 14px; border-radius: 12px; border: 1px solid #cfd4e6; background: #fff; color: var(--ink); transition: border-color 0.15s, box-shadow 0.15s; }
	input::placeholder, textarea::placeholder { color: #8e96b4; }
	input:not([type='checkbox']):not([type='file']):not([type='search']):focus, textarea:focus, select:focus { outline: 0; border-color: var(--ac); box-shadow: 0 0 0 4px var(--ac-soft); }
	input[type='file'] { width: 100%; padding: 10px; border: 1.5px dashed #b9c0da; border-radius: 12px; background: var(--mist); color: var(--ink2); }
	textarea { resize: vertical; }
	.two { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
	label.chk { display: flex; align-items: center; gap: 8px; color: var(--ink); font-weight: 500; }
	.bkpick { display: flex; gap: 6px; flex-wrap: wrap; }
	.withlogo { display: flex; align-items: center; gap: 10px; }
	.withlogo input { flex: 1; min-width: 0; }

	/* input banyak foto */
	.field { display: grid; gap: 8px; }
	.fl { font-size: 0.84rem; font-weight: 600; color: var(--ink2); }
	.drop { justify-items: center; text-align: center; gap: 2px; padding: 20px 14px; border: 1.5px dashed #aab3d6; border-radius: 16px; background: var(--mist); color: var(--ink); cursor: pointer; transition: border-color 0.2s, background 0.2s; }
	.drop:hover { border-color: var(--ac); background: var(--ac-soft); }
	.drop .material-symbols-rounded { font-size: 34px; color: var(--ac); }
	.drop b { font-size: 0.92rem; }
	.drop small { font-weight: 500; }
	.gedit { list-style: none; margin: 0; padding: 0; display: grid; grid-template-columns: repeat(auto-fill, minmax(104px, 1fr)); gap: 10px; }
	.gedit li { position: relative; aspect-ratio: 1; border-radius: 14px; overflow: hidden; background: var(--mist); border: 1px solid var(--line); }
	.gedit img { width: 100%; height: 100%; object-fit: cover; display: block; }
	.gedit em { position: absolute; left: 6px; top: 6px; font-style: normal; font-size: 0.68rem; font-weight: 700; padding: 2px 8px; border-radius: 99px; background: var(--ac); color: #fff; }
	.gedit .tools { position: absolute; left: 0; right: 0; bottom: 0; display: flex; justify-content: center; gap: 4px; padding: 14px 4px 5px; background: linear-gradient(transparent, rgba(17, 22, 43, 0.75)); }
	.gedit .tools button { width: 28px; height: 28px; padding: 0; display: grid; place-items: center; border: 0; border-radius: 8px; background: rgba(255, 255, 255, 0.95); color: var(--ink); }
	.gedit .tools button:disabled { opacity: 0.35; cursor: not-allowed; }
	.gedit .tools button.del { color: var(--bad); }
	.gedit .tools .material-symbols-rounded { font-size: 17px; }

	/* ===== FOOTER & MISC ===== */
	.foot { display: flex; justify-content: space-between; gap: 8px 24px; flex-wrap: wrap; padding: 22px clamp(16px, 3vw, 56px); background: var(--ink); color: #b6bddf; font-size: 0.86rem; }
	.foot b { color: #fff; }
	.toast { position: fixed; left: 50%; bottom: 24px; transform: translateX(-50%); z-index: 90; background: var(--ink); color: #fff; padding: 12px 20px; border-radius: 14px; font-weight: 600; box-shadow: 0 16px 40px -10px rgba(0, 0, 0, 0.5); max-width: calc(100vw - 32px); animation: toastIn 0.45s cubic-bezier(0.2, 1.2, 0.3, 1) both; }
	@keyframes toastIn { from { opacity: 0; translate: 0 26px; } }
	.skel { height: 340px; border-radius: 22px; background: linear-gradient(100deg, #e8eaf4 30%, #f6f7fb 50%, #e8eaf4 70%); background-size: 200% 100%; animation: shim 1.3s linear infinite; }
	@keyframes shim { to { background-position: -200% 0; } }
	.totop { position: fixed; right: 20px; bottom: 22px; z-index: 40; width: 46px; height: 46px; padding: 0; display: grid; place-items: center; border-radius: 50%; border: 0; background: var(--ink); color: var(--gold); box-shadow: 0 12px 26px -8px rgba(17, 22, 43, 0.55); opacity: 0; translate: 0 20px; pointer-events: none; transition: opacity 0.3s, translate 0.3s, background 0.2s; }
	.totop.show { opacity: 1; translate: 0 0; pointer-events: auto; }
	.totop:hover { background: var(--ac); }

	/* latar */
	.bgc { position: fixed; inset: 0; width: 100%; height: 100%; z-index: 0; pointer-events: none; }
	.cursor { position: fixed; left: 0; top: 0; width: 480px; height: 480px; margin: -240px 0 0 -240px; border-radius: 50%; background: radial-gradient(circle, rgba(47, 91, 255, 0.14), transparent 65%); pointer-events: none; z-index: 0; opacity: 0; transition: opacity 0.5s; will-change: transform; }

	/* splash */
	.boot { position: fixed; inset: 0; z-index: 100; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 16px; background: var(--mist); color: var(--mut); transition: opacity 0.6s 0.1s, visibility 0.6s 0.1s; }
	.boot.out { opacity: 0; visibility: hidden; }
	.bootmark { position: relative; width: 70px; height: 70px; display: grid; place-items: center; }
	.bootmark .mark { width: 56px; height: 56px; font-size: 1.8rem; border-radius: 18px 18px 18px 5px; animation: pulseMark 1.4s ease-in-out infinite; }
	.bootmark i { position: absolute; inset: 0; border-radius: 50%; border: 2.5px solid transparent; border-top-color: var(--ac); animation: spin 0.9s linear infinite; }
	@keyframes spin { to { rotate: 360deg; } }
	@keyframes pulseMark { 50% { scale: 1.1; } }
	.brand:hover .mark { animation: wig 0.6s; }
	@keyframes wig { 25% { rotate: -10deg; } 75% { rotate: 10deg; } }

	/* ikon Google (Material Symbols) */
	.material-symbols-rounded { font-family: 'Material Symbols Rounded'; font-weight: normal; font-style: normal; font-size: 24px; line-height: 1; letter-spacing: normal; text-transform: none; display: inline-block; white-space: nowrap; direction: ltr; font-feature-settings: 'liga'; -webkit-font-smoothing: antialiased; user-select: none; }
	.track .material-symbols-rounded { font-size: 18px; vertical-align: -4px; margin-right: 7px; color: var(--ac); }

	/* ===== RESPONSIF ===== */
	@media (max-width: 900px) {
		.hero { grid-template-columns: 1fr; }
		.hr { display: none; }
	}
	@media (max-width: 760px) {
		.mt { display: none; }
		.two { grid-template-columns: 1fr; }
		.bar { gap: 10px; }
		.bar nav { order: 3; width: 100%; flex: none; overflow-x: auto; }
		.who { margin-left: auto; }
		.omain { min-width: 0; flex-basis: calc(100% - 80px); }
		.oact { width: 100%; }
		.modal.wide { display: block; overflow: auto; max-height: min(92dvh, 760px); }
		.dbody { --pd: 20px; padding-top: 20px; overflow: visible; max-height: none; }
		.gal { aspect-ratio: 4 / 3; }
		.gnav { width: 36px; height: 36px; }
	}
	@media (max-width: 640px) {
		.overlay { align-items: end; padding: 0; }
		.modal, .modal.slim, .modal.wide { width: 100%; max-height: 92dvh; border-radius: 24px 24px 0 0; animation: sheet 0.3s cubic-bezier(0.2, 0.8, 0.2, 1) both; }
		.modal:not(.wide) { padding: 24px 18px calc(24px + env(safe-area-inset-bottom)); }
		.modal h2 { font-size: 1.35rem; }
		.buyrow { padding-bottom: calc(14px + env(safe-area-inset-bottom)); }
		.buyrow > .solid { flex: 1; }
		.amt { font-size: 1.7rem; }
		.acc b { font-size: 1.15rem; }
		.toast { bottom: 16px; }
		.hero { border-radius: 24px; }
		.cards { grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap: 14px; }
	}
	@media (prefers-reduced-motion: reduce) {
		* { transition: none !important; animation: none !important; }
		.app :global(.rv) { opacity: 1; translate: none; }
		.card { transform: none !important; }
		.bgc, .cursor { display: none; }
	}
</style>
