<!DOCTYPE html>
<html lang="ar" dir="rtl">
	<head>
		<meta charset="UTF-8">
			<meta name="viewport" content="width=device-width, initial-scale=1.0">
				<title>Luxury Market | متجر النخبة</title>
				<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;500;700;900&display=swap" rel="stylesheet">
					<script src="https://cdn.jsdelivr.net/npm/sweetalert2@11"></script>
					<style>
						:root {
						--main-gold: #c5a059;
						--dark-blue: #0f172a;
						--soft-white: #f8fafc;
						--glass: rgba(255, 255, 255, 0.9);
						}

						* { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Cairo', sans-serif; }

						body { background-color: #f1f5f9; color: var(--dark-blue); overflow-x: hidden; }

						/* شريط الاتصال العلوي */
						.top-bar {
						background: var(--dark-blue);
						color: white;
						text-align: center;
						padding: 8px;
						font-size: 0.9rem;
						letter-spacing: 1px;
						}
						.top-bar span { color: var(--main-gold); font-weight: bold; }

						/* الهيدر */
						header {
						background: var(--glass);
						backdrop-filter: blur(10px);
						padding: 20px 5%;
						display: flex;
						justify-content: space-between;
						align-items: center;
						position: sticky;
						top: 0;
						z-index: 1000;
						box-shadow: 0 4px 30px rgba(0,0,0,0.05);
						}

						.logo { font-weight: 900; font-size: 1.8rem; color: var(--dark-blue); }
						.logo span { color: var(--main-gold); }

						.nav-filters { display: flex; gap: 10px; overflow-x: auto; padding: 10px 0; }
						.nav-filters button {
						background: white;
						border: 1px solid #e2e8f0;
						padding: 8px 20px;
						border-radius: 50px;
						cursor: pointer;
						white-space: nowrap;
						transition: 0.3s;
						font-weight: 500;
						}
						.nav-filters button.active, .nav-filters button:hover {
						background: var(--dark-blue);
						color: white;
						border-color: var(--dark-blue);
						}

						/* حاوية المحتوى */
						.main-container {
						display: grid;
						grid-template-columns: 1fr 350px;
						gap: 30px;
						padding: 40px 5%;
						}

						/* شبكة المنتجات */
						.products-grid {
						display: grid;
						grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
						gap: 25px;
						}

						.card {
						background: white;
						border-radius: 20px;
						overflow: hidden;
						position: relative;
						transition: 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
						border: 1px solid #f1f5f9;
						}
						.card:hover { transform: translateY(-10px); box-shadow: 0 20px 40px rgba(0,0,0,0.1); }

						.image-container { position: relative; width: 100%; height: 300px; overflow: hidden; }
						.image-container img { width: 100%; height: 100%; object-fit: cover; transition: 0.5s; }
						.card:hover img { scale: 1.1; }

						.category-badge {
						position: absolute;
						top: 15px;
						left: 15px;
						background: var(--glass);
						padding: 5px 15px;
						border-radius: 20px;
						font-size: 0.7rem;
						font-weight: bold;
						text-transform: uppercase;
						}

						.card-info { padding: 20px; text-align: center; }
						.card-info h3 { font-size: 1.1rem; margin-bottom: 10px; color: #1e293b; }
						.card-info .price { font-size: 1.3rem; font-weight: 800; color: var(--main-gold); margin-bottom: 15px; }

						.btn-add {
						width: 100%;
						background: var(--dark-blue);
						color: white;
						border: none;
						padding: 12px;
						border-radius: 12px;
						cursor: pointer;
						font-weight: bold;
						display: flex;
						justify-content: center;
						align-items: center;
						gap: 10px;
						transition: 0.3s;
						}
						.btn-add:hover { background: var(--main-gold); }

						/* سلة التسوق المتطورة */
						.cart-panel {
						background: white;
						border-radius: 25px;
						padding: 25px;
						height: fit-content;
						position: sticky;
						top: 110px;
						box-shadow: 0 10px 30px rgba(0,0,0,0.05);
						}
						.cart-title { font-size: 1.4rem; margin-bottom: 20px; display: flex; align-items: center; gap: 10px; }
						.cart-items { max-height: 400px; overflow-y: auto; margin-bottom: 20px; }
						.cart-item {
						display: flex;
						align-items: center;
						gap: 15px;
						margin-bottom: 15px;
						padding-bottom: 10px;
						border-bottom: 1px solid #f1f5f9;
						}
						.cart-item img { width: 50px; height: 50px; border-radius: 10px; object-fit: cover; }
						.cart-item-info h4 { font-size: 0.9rem; }
						.cart-item-info p { font-size: 0.8rem; color: var(--main-gold); font-weight: bold; }

						.total-box {
						background: #f8fafc;
						padding: 20px;
						border-radius: 15px;
						margin-top: 20px;
						}
						.total-row { display: flex; justify-content: space-between; margin-bottom: 10px; font-weight: bold; }
						.btn-checkout {
						width: 100%;
						background: #10b981;
						color: white;
						border: none;
						padding: 18px;
						border-radius: 15px;
						font-size: 1.1rem;
						font-weight: bold;
						cursor: pointer;
						margin-top: 15px;
						transition: 0.3s;
						}
						.btn-checkout:hover { background: #059669; transform: scale(1.02); }

						/* موبايل */
						@media (max-width: 1000px) {
						.main-container { grid-template-columns: 1fr; }
						.cart-panel { position: fixed; bottom: 0; left: 0; right: 0; z-index: 2000; border-radius: 25px 25px 0 0; display: none; }
						.cart-panel.active { display: block; }
						}
					</style>
				</head>
	<body>

		<div class="top-bar">
			للطلب السريع عبر الواتساب أو الهاتف: <span>0601497772</span>
		</div>

		<header>
			<div class="logo">
				سوق<span>الأمل</span>
			</div>
			<div class="nav-filters" id="filters">
				<button class="active" onclick="filterData('all', this)">الكل</button>
				<button onclick="filterData('electronics', this)">إلكترونيات</button>
				<button onclick="filterData('watches', this)">ساعات</button>
				<button onclick="filterData('clothes', this)">ملابس</button>
				<button onclick="filterData('clothes', this)">ملابس نسائية</button>
				<button onclick="filterData('home', this)">منزلية</button>
				<button onclick="filterData('shoes', this)">أحذية</button>
			</div>
		</header>

		<div class="main-container">
			<main class="products-grid" id="productsDisplay">
			</main>

			<aside class="cart-panel">
				<div class="cart-title">🛒 سلة المشتريات</div>
				<div class="cart-items" id="cartItems">
					<p style="text-align: center; color: #94a3b8;">السلة فارغة حالياً</p>
				</div>

				<div class="total-box">
					<div class="total-row">
						<span>المجموع الإجمالي:</span>
						<span id="totalPrice">0 درهم</span>
					</div>
					<button class="btn-checkout" onclick="confirmOrder()">إرسال الطلب عبر الواتساب</button>
				</div>
			</aside>
		</div>

		<script>
			const products = [
			{ id: 1, name: "آيفون 15 برو ماكس - 256GB", category: "electronics", price: 13500, img: "https://images.unsplash.com/photo-1696446701796-da61225697cc?w=500" },
			{ id: 2, name: "ساعة رولكس ديت جست مذهبة", category: "watches", price: 18000, img: "https://images.unsplash.com/photo-1547996160-81dfa63595aa?w=500" },
			{ id: 3, name: "شاشة سامسونج QLED 65", category: "electronics", price: 9500, img: "https://images.unsplash.com/photo-1593784991095-a205069470b6?w=500" },
			{ id: 4, name: "طقم رسمي إيطالي فاخر", category: "clothes", price: 2200, img: "https://images.unsplash.com/photo-1593030103066-0093718efeb9?w=500" },
			{ id: 5, name: "ماكينة قهوة ديلونجي", category: "home", price: 4800, img: "https://applianceeg.com/wp-content/uploads/2022/05/%D9%85%D8%A7%D9%83%D9%8A%D9%86%D8%A9-%D8%AA%D8%AD%D8%B6%D9%8A%D8%B1-%D8%A7%D9%84%D9%82%D9%87%D9%88%D8%A9-%D9%85%D8%B9-%D9%81%D9%88%D9%87%D8%A9-%D9%84%D8%B9%D9%85%D9%84-%D8%B1%D8%BA%D9%88%D8%A9-%D8%A7%D9%84%D8%AD%D9%84%D9%8A%D8%A8-%D9%85%D9%86-%D8%AF%D9%8A%D9%84%D9%88%D9%86%D8%AC%D9%8A-%D8%A7%D8%B3%D9%88%D8%AF-EC260.BK_-scaled.jpg" },
			{ id: 6, name: "حذاء رياضي Yeezy Boost", category: "shoes", price: 3200, img: "https://images.unsplash.com/photo-1525966222134-fcfa99b8ae77?w=500" },
			{ id: 7, name: "آيباد برو M2 الجديد", category: "electronics", price: 11000, img: "https://images.unsplash.com/photo-1544244015-0df4b3ffc6b0?w=500" },
			{ id: 8, name: "Box Tv Android", category: "watches", price: 7500, img: "https://www.box-tv-android.fr/wp-content/uploads/2024/04/apple_tv_4k-768x520.jpg" },
			{ id: 9, name: "ثلاجة LG سمارت الذكية", category: "home", price: 15500, img: "https://tugarmasr.com/wp-content/uploads/2024/09/%D8%A7%D9%84%D8%AC%D9%8A%D9%8A.png" }
			];

			let cart = [];

			function renderProducts(data) {
			const container = document.getElementById('productsDisplay');
			container.innerHTML = data.map(item => `
			<div class="card">
				<div class="image-container">
					<span class="category-badge">${item.category}</span>
					<img src="${item.img}" alt="${item.name}">
                    </div>
				<div class="card-info">
					<h3>${item.name}</h3>
					<p class="price">${item.price.toLocaleString()} درهم</p>
					<button class="btn-add" onclick="addToCart(${item.id})">
						<span>إضافة للسلة</span>
					</button>
				</div>
			</div>
			`).join('');
			}

			function filterData(cat, btn) {
			document.querySelectorAll('.nav-filters button').forEach(b => b.classList.remove('active'));
			btn.classList.add('active');

			const filtered = cat === 'all' ? products : products.filter(p => p.category === cat);
			renderProducts(filtered);
			}

			function addToCart(id) {
			const product = products.find(p => p.id === id);
			cart.push(product);
			updateCartUI();

			Swal.fire({
			title: 'تمت الإضافة!',
			text: `${product.name} أصبح في سلتك`,
			icon: 'success',
			toast: true,
			position: 'bottom-start',
			showConfirmButton: false,
			timer: 2000
			});
			}

			function updateCartUI() {
			const container = document.getElementById('cartItems');
			const totalEl = document.getElementById('totalPrice');

			if(cart.length === 0) {
			container.innerHTML = '<p style="text-align: center; color: #94a3b8;">السلة فارغة حالياً</p>';
			totalEl.innerText = "0 درهم";
			return;
			}

			container.innerHTML = cart.map((item, index) => `
			<div class="cart-item">
				<img src="${item.img}">
					<div class="cart-item-info">
						<h4>${item.name}</h4>
						<p>${item.price.toLocaleString()} درهم</p>
					</div>
				</div>
			`).join('');

			const total = cart.reduce((acc, curr) => acc + curr.price, 0);
			totalEl.innerText = `${total.toLocaleString()} درهم`;
			}

			function confirmOrder() {
			if(cart.length === 0) {
			Swal.fire('السلة فارغة', 'يرجى اختيار منتجاتك أولاً', 'info');
			return;
			}

			Swal.fire({
			title: 'تأكيد الطلبية',
			text: 'سيتم تحويلك لتأكيد الطلب عبر واتساب أو الهاتف 0601497772',
			icon: 'question',
			showCancelButton: true,
			confirmButtonColor: '#10b981',
			confirmButtonText: 'نعم، أرسل الطلب',
			cancelButtonText: 'إلغاء'
			}).then((result) => {
			if (result.isConfirmed) {
			Swal.fire('تم الإرسال!', 'سنتواصل معك في أقرب وقت ممكن.', 'success');
			cart = [];
			updateCartUI();
			}
			});
			}

			// البداية
			renderProducts(products);
		</script>
	</body>
</html>
