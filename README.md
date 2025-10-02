[my-website.txt](https://github.com/user-attachments/files/22660013/my-website.txt)
/* ===== ЗМІННІ CSS ===== */
:root {
  /* Основні кольори */
  --primary: #2563eb;
  --primary-dark: #1e40af;
  --primary-light: #60a5fa;
  --primary-rgb: 37, 99, 235;
  
  --secondary: #7c3aed;
  --secondary-dark: #6d28d9;
  --secondary-light: #a78bfa;
  
  --accent: #ec4899;
  --accent-dark: #db2777;
  --accent-light: #f9a8d4;
  
  --success: #10b981;
  --warning: #f59e0b;
  --danger: #ef4444;
  
  /* Нейтральні кольори */
  --white: #ffffff;
  --black: #000000;
  --gray-50: #f9fafb;
  --gray-100: #f3f4f6;
  --gray-200: #e5e7eb;
  --gray-300: #d1d5db;
  --gray-400: #9ca3af;
  --gray-500: #6b7280;
  --gray-600: #4b5563;
  --gray-700: #374151;
  --gray-800: #1f2937;
  --gray-900: #111827;
  
  /* Шрифти */
  --font-sans: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Inter', sans-serif;
  --font-mono: 'SF Mono', 'Monaco', 'Consolas', monospace;
  
  /* Розміри */
  --radius-sm: 0.375rem;
  --radius: 0.75rem;
  --radius-lg: 1rem;
  --radius-xl: 1.5rem;
  --radius-full: 9999px;
  
  /* Тіні */
  --shadow-xs: 0 1px 2px 0 rgb(0 0 0 / 0.05);
  --shadow-sm: 0 1px 3px 0 rgb(0 0 0 / 0.1), 0 1px 2px -1px rgb(0 0 0 / 0.1);
  --shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);
  --shadow-md: 0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);
  --shadow-lg: 0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);
  --shadow-xl: 0 25px 50px -12px rgb(0 0 0 / 0.25);
  --shadow-inner: inset 0 2px 4px 0 rgb(0 0 0 / 0.05);
  
  /* Анімації */
  --transition-fast: 150ms cubic-bezier(0.4, 0, 0.2, 1);
  --transition: 300ms cubic-bezier(0.4, 0, 0.2, 1);
  --transition-slow: 500ms cubic-bezier(0.4, 0, 0.2, 1);
  
  /* Z-індекси */
  --z-dropdown: 1000;
  --z-sticky: 1020;
  --z-fixed: 1030;
  --z-modal-backdrop: 1040;
  --z-modal: 1050;
  --z-popover: 1060;
  --z-tooltip: 1070;
}

/* ===== ТЕМНА ТЕМА ===== */
[data-theme="dark"] {
  --gray-50: #111827;
  --gray-100: #1f2937;
  --gray-200: #374151;
  --gray-300: #4b5563;
  --gray-400: #6b7280;
  --gray-500: #9ca3af;
  --gray-600: #d1d5db;
  --gray-700: #e5e7eb;
  --gray-800: #f3f4f6;
  --gray-900: #f9fafb;
  
  --shadow-sm: 0 1px 3px 0 rgb(255 255 255 / 0.05);
  --shadow: 0 4px 6px -1px rgb(255 255 255 / 0.05);
}

/* ===== БАЗОВІ СТИЛІ ===== */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  font-size: 16px;
  scroll-behavior: smooth;
  -webkit-tap-highlight-color: transparent;
}

body {
  font-family: var(--font-sans);
  font-size: 1rem;
  line-height: 1.6;
  color: var(--gray-900);
  background-color: var(--gray-50);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* ===== ТИПОГРАФІЯ ===== */
h1, h2, h3, h4, h5, h6 {
  font-weight: 700;
  line-height: 1.2;
  color: var(--gray-900);
}

h1 {
  font-size: clamp(2rem, 5vw, 3.5rem);
  margin-bottom: 1.5rem;
}

h2 {
  font-size: clamp(1.5rem, 4vw, 2.5rem);
  margin-bottom: 1.25rem;
}

h3 {
  font-size: clamp(1.25rem, 3vw, 1.875rem);
  margin-bottom: 1rem;
}

h4 {
  font-size: clamp(1.125rem, 2vw, 1.5rem);
  margin-bottom: 0.875rem;
}

p {
  margin-bottom: 1rem;
  color: var(--gray-700);
}

a {
  color: var(--primary);
  text-decoration: none;
  transition: color var(--transition-fast);
}

a:hover {
  color: var(--primary-dark);
}

/* ===== УТИЛІТАРНІ КЛАСИ ===== */
.container {
  width: 100%;
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
}

@media (min-width: 640px) {
  .container { padding: 0 1.5rem; }
}

@media (min-width: 1024px) {
  .container { padding: 0 2rem; }
}

.section {
  padding: 3rem 0;
}

@media (min-width: 768px) {
  .section { padding: 5rem 0; }
}

.text-center { text-align: center; }
.text-left { text-align: left; }
.text-right { text-align: right; }

.text-gradient {
  background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  display: inline-block;
}

.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}

/* ===== КНОПКИ ===== */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  padding: 0.75rem 1.5rem;
  font-size: 1rem;
  font-weight: 600;
  line-height: 1;
  border: none;
  border-radius: var(--radius);
  cursor: pointer;
  transition: all var(--transition);
  text-decoration: none;
  white-space: nowrap;
  user-select: none;
  position: relative;
  overflow: hidden;
}

.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-sm {
  padding: 0.5rem 1rem;
  font-size: 0.875rem;
}

.btn-lg {
  padding: 1rem 2rem;
  font-size: 1.125rem;
}

/* Primary Button */
.btn-primary {
  background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
  color: white;
  box-shadow: var(--shadow);
}

.btn-primary:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: var(--shadow-lg);
}

.btn-primary:active:not(:disabled) {
  transform: translateY(0);
}

/* Secondary Button */
.btn-secondary {
  background: white;
  color: var(--gray-700);
  border: 2px solid var(--gray-200);
}

.btn-secondary:hover:not(:disabled) {
  border-color: var(--primary);
  color: var(--primary);
}

/* Outline Button */
.btn-outline {
  background: transparent;
  color: var(--primary);
  border: 2px solid var(--primary);
}

.btn-outline:hover:not(:disabled) {
  background: var(--primary);
  color: white;
}

/* Success Button */
.btn-success {
  background: var(--success);
  color: white;
}

.btn-success:hover:not(:disabled) {
  background: #059669;
  transform: translateY(-2px);
  box-shadow: var(--shadow-lg);
}

/* ===== HEADER ===== */
.site-header {
  background: white;
  box-shadow: var(--shadow-sm);
  position: sticky;
  top: 0;
  z-index: var(--z-sticky);
  transition: all var(--transition);
}

.site-header.scrolled {
  box-shadow: var(--shadow-md);
}

.header-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1rem 0;
}

.logo {
  font-size: 1.5rem;
  font-weight: 800;
  color: var(--primary);
  display: flex;
  align-items: center;
  gap: 0.5rem;
  transition: transform var(--transition);
}

.logo:hover {
  transform: scale(1.05);
  color: var(--primary);
}

.nav {
  display: none;
  align-items: center;
  gap: 2rem;
}

@media (min-width: 768px) {
  .nav { display: flex; }
}

.nav-link {
  font-weight: 500;
  color: var(--gray-600);
  position: relative;
  padding: 0.5rem 0;
  transition: color var(--transition-fast);
}

.nav-link:hover {
  color: var(--primary);
}

.nav-link.is-active {
  color: var(--primary);
}

.nav-link.is-active::after {
  content: '';
  position: absolute;
  bottom: -4px;
  left: 0;
  right: 0;
  height: 2px;
  background: var(--primary);
}

.header-actions {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.cart-btn {
  background: var(--gray-100);
  color: var(--gray-700);
  padding: 0.5rem 1rem;
  border-radius: var(--radius-full);
  display: flex;
  align-items: center;
  gap: 0.5rem;
  transition: all var(--transition);
}

.cart-btn:hover {
  background: var(--primary);
  color: white;
  transform: scale(1.05);
}

#cartCount, #cartCountFooter {
  background: var(--accent);
  color: white;
  border-radius: var(--radius-full);
  padding: 0.125rem 0.5rem;
  font-size: 0.75rem;
  font-weight: 600;
  min-width: 1.5rem;
  text-align: center;
}

.burger {
  display: block;
  background: none;
  border: none;
  font-size: 1.5rem;
  cursor: pointer;
  color: var(--gray-700);
  padding: 0.5rem;
}

@media (min-width: 768px) {
  .burger { display: none; }
}

/* ===== HERO SECTION ===== */
.hero {
  background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
  color: white;
  padding: 5rem 0 6rem;
  position: relative;
  overflow: hidden;
}

.hero::before {
  content: '';
  position: absolute;
  top: -50%;
  right: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(circle, rgba(255,255,255,0.1) 1px, transparent 1px);
  background-size: 50px 50px;
  animation: moveBackground 60s linear infinite;
}

@keyframes moveBackground {
  to { transform: translate(50px, 50px); }
}

.hero h1 {
  color: white;
  margin-bottom: 1.5rem;
  animation: fadeInUp 0.8s ease-out;
}

.hero p {
  font-size: 1.25rem;
  color: rgba(255, 255, 255, 0.9);
  margin-bottom: 2.5rem;
  animation: fadeInUp 0.8s ease-out 0.2s backwards;
}

.hero-cta {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
  justify-content: center;
  animation: fadeInUp 0.8s ease-out 0.4s backwards;
}

.hero-stats {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 2rem;
  margin-top: 5rem;
  padding-top: 3rem;
  border-top: 1px solid rgba(255, 255, 255, 0.2);
  animation: fadeInUp 0.8s ease-out 0.6s backwards;
}

.stat-item {
  text-align: center;
}

.stat-number {
  font-size: 2.5rem;
  font-weight: 800;
  margin-bottom: 0.5rem;
  background: linear-gradient(135deg, white 0%, rgba(255,255,255,0.8) 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.stat-label {
  font-size: 0.875rem;
  opacity: 0.9;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

/* ===== FEATURE CARDS ===== */
.features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
}

.feature-card {
  background: white;
  padding: 2rem;
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow);
  transition: all var(--transition);
  position: relative;
  overflow: hidden;
}

.feature-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: linear-gradient(90deg, var(--primary) 0%, var(--secondary) 100%);
  transform: translateX(-100%);
  transition: transform var(--transition);
}

.feature-card:hover {
  transform: translateY(-5px);
  box-shadow: var(--shadow-xl);
}

.feature-card:hover::before {
  transform: translateX(0);
}

.feature-icon {
  width: 60px;
  height: 60px;
  background: linear-gradient(135deg, rgba(var(--primary-rgb), 0.1) 0%, rgba(var(--primary-rgb), 0.2) 100%);
  border-radius: var(--radius);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.75rem;
  margin-bottom: 1.5rem;
}

.feature-card h3 {
  font-size: 1.25rem;
  margin-bottom: 0.75rem;
  color: var(--gray-900);
}

.feature-card p {
  color: var(--gray-600);
  margin: 0;
}

/* ===== PRODUCT CARDS ===== */
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 2rem;
}

.product-card {
  background: white;
  border-radius: var(--radius-lg);
  overflow: hidden;
  box-shadow: var(--shadow);
  transition: all var(--transition);
  position: relative;
}

.product-card:hover {
  transform: translateY(-5px);
  box-shadow: var(--shadow-xl);
}

.product-image {
  position: relative;
  height: 250px;
  overflow: hidden;
  background: var(--gray-100);
}

.product-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform var(--transition);
}

.product-card:hover .product-image img {
  transform: scale(1.1);
}

.product-badge {
  position: absolute;
  top: 1rem;
  right: 1rem;
  background: var(--accent);
  color: white;
  padding: 0.375rem 0.75rem;
  border-radius: var(--radius-full);
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.025em;
}

.product-info {
  padding: 1.5rem;
}

.product-category {
  font-size: 0.875rem;
  color: var(--gray-500);
  margin-bottom: 0.5rem;
}

.product-title {
  font-size: 1.125rem;
  font-weight: 600;
  color: var(--gray-900);
  margin-bottom: 1rem;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.product-price {
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--primary);
  margin-bottom: 1rem;
}

.product-actions {
  display: flex;
  gap: 0.5rem;
}

.product-actions .btn {
  flex: 1;
}

.btn-icon {
  padding: 0.75rem;
  min-width: unset;
}

/* ===== CATEGORIES ===== */
.categories-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
}

.category-card {
  background: white;
  padding: 2rem;
  border-radius: var(--radius-lg);
  text-align: center;
  box-shadow: var(--shadow);
  transition: all var(--transition);
  cursor: pointer;
  text-decoration: none;
  display: block;
}

.category-card:hover {
  transform: translateY(-5px);
  box-shadow: var(--shadow-xl);
}

.category-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
  display: block;
}

.category-card h3 {
  color: var(--gray-900);
  margin-bottom: 0.5rem;
}

.category-card p {
  color: var(--gray-600);
  font-size: 0.875rem;
  margin: 0;
}

/* ===== CTA SECTION ===== */
.cta-section {
  background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
  color: white;
  padding: 5rem 0;
  text-align: center;
  position: relative;
  overflow: hidden;
}

.cta-section::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: url("data:image/svg+xml,%3Csvg width='100' height='100' viewBox='0 0 100 100' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='%23ffffff' fill-opacity='0.03'%3E%3Cpath d='M0 0h100v100H0z'/%3E%3Cpath d='M0 0l50 50-50 50M50 0l50 50-50 50' /%3E%3C/g%3E%3C/svg%3E");
  animation: moveBackground 30s linear infinite;
}

.cta-content {
  position: relative;
  z-index: 1;
}

.cta-content h2 {
  color: white;
  margin-bottom: 1rem;
}

.cta-content p {
  color: rgba(255, 255, 255, 0.9);
  font-size: 1.25rem;
  margin-bottom: 2rem;
}

.cta-buttons {
  display: flex;
  gap: 1rem;
  justify-content: center;
  flex-wrap: wrap;
}

/* ===== FOOTER ===== */
.site-footer {
  background: var(--gray-900);
  color: var(--gray-400);
  padding: 3rem 0 1rem;
}

.footer-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 3rem;
  margin-bottom: 3rem;
}

.footer-column h4 {
  color: white;
  font-size: 1rem;
  margin-bottom: 1.5rem;
  font-weight: 600;
}

.footer-column .logo {
  color: white;
  margin-bottom: 1rem;
}

.list {
  list-style: none;
}

.list li {
  margin-bottom: 0.75rem;
}

.list a {
  color: var(--gray-400);
  transition: color var(--transition-fast);
}

.list a:hover {
  color: white;
}

.list a.is-active {
  color: var(--primary-light);
}

.contact-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 0.75rem;
}

.contact-item a {
  color: var(--gray-400);
}

.contact-item a:hover {
  color: white;
}

.social-links {
  display: flex;
  gap: 1rem;
  margin-top: 1.5rem;
}

.social-links a {
  width: 40px;
  height: 40px;
  background: var(--gray-800);
  border-radius: var(--radius);
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all var(--transition);
}

.social-links a:hover {
  background: var(--primary);
  transform: translateY(-2px);
}

.footer-bottom {
  padding-top: 2rem;
  border-top: 1px solid var(--gray-800);
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 1rem;
}

/* ===== ANIMATIONS ===== */
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes slideInRight {
  from {
    opacity: 0;
    transform: translateX(30px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.05); }
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

/* ===== LOADING STATES ===== */
.loading {
  display: inline-block;
  width: 20px;
  height: 20px;
  border: 3px solid rgba(0, 0, 0, 0.1);
  border-radius: 50%;
  border-top-color: var(--primary);
  animation: spin 1s linear infinite;
}

.skeleton {
  background: linear-gradient(90deg, var(--gray-200) 25%, var(--gray-300) 50%, var(--gray-200) 75%);
  background-size: 200% 100%;
  animation: loading 1.5s infinite;
}

@keyframes loading {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}

/* ===== MOBILE MENU ===== */
@media (max-width: 767px) {
  .nav {
    position: fixed;
    top: 0;
    right: -100%;
    width: 80%;
    max-width: 320px;
    height: 100vh;
    background: white;
    box-shadow: var(--shadow-xl);
    padding: 2rem;
    transition: right var(--transition);
    z-index: var(--z-modal);
    overflow-y: auto;
    flex-direction: column;
    align-items: flex-start;
  }

  .nav.open {
    right: 0;
  }

  .nav-link {
    width: 100%;
    padding: 1rem 0;
    border-bottom: 1px solid var(--gray-100);
  }
}

/* ===== RESPONSIVE ===== */
@media (max-width: 640px) {
  .hero {
    padding: 3rem 0 4rem;
  }
  
  .hero h1 {
    font-size: 2rem;
  }
  
  .grid {
    grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
    gap: 1rem;
  }
}

/* ===== PRICING CARDS ===== */
.pricing-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
  margin-top: 3rem;
}

.pricing-card {
  background: white;
  border-radius: var(--radius-lg);
  padding: 2rem;
  box-shadow: var(--shadow);
  position: relative;
  transition: all var(--transition);
}

.pricing-card:hover {
  transform: translateY(-5px);
  box-shadow: var(--shadow-xl);
}

.pricing-card.popular {
  border: 2px solid var(--primary);
  transform: scale(1.05);
}

.popular-badge {
  position: absolute;
  top: -1rem;
  left: 50%;
  transform: translateX(-50%);
  background: var(--primary);
  color: white;
  padding: 0.5rem 1.5rem;
  border-radius: var(--radius-full);
  font-size: 0.875rem;
  font-weight: 600;
}

.plan-name {
  font-size: 1.5rem;
  font-weight: 700;
  margin-bottom: 0.5rem;
}

.plan-price {
  display: flex;
  align-items: baseline;
  gap: 0.25rem;
  margin: 1.5rem 0;
}

.price-amount {
  font-size: 3rem;
  font-weight: 800;
  color: var(--primary);
}

.price-currency {
  font-size: 1.5rem;
  color: var(--gray-500);
}

.price-period {
  color: var(--gray-500);
}

.plan-features {
  margin: 2rem 0;
}

.feature-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.75rem 0;
  border-bottom: 1px solid var(--gray-100);
}

.feature-item:last-child {
  border-bottom: none;
}

.feature-icon {
  color: var(--success);
  font-size: 1.25rem;
}

/* ===== FORMS ===== */
.form-group {
  margin-bottom: 1.5rem;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  font-


// ===== ГЛОБАЛЬНІ ЗМІННІ =====
let cart = JSON.parse(localStorage.getItem('dropmarket_cart')) || [];
let currentPage = 1;
let itemsPerPage = 12;
let currentCategory = '';
let currentSort = 'popular';
let searchQuery = '';

// ===== ДАНІ ТОВАРІВ =====
const products = [
  {
    id: 1,
    title: "Бездротові навушники Sony WH-1000XM4",
    price: 8999,
    category: "gadgets",
    image: "https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=400&h=300&fit=crop",
    badge: "ХІТ",
    rating: 4.8,
    description: "Преміальні навушники з активним шумозаглушенням"
  },
  {
    id: 2,
    title: "Смарт-годинник Apple Watch Series 8",
    price: 15999,
    category: "gadgets",
    image: "https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=400&h=300&fit=crop",
    badge: "НОВИНКА",
    rating: 4.9,
    description: "Найновіший смарт-годинник від Apple"
  },
  {
    id: 3,
    title: "Екшн-камера GoPro Hero 11",
    price: 14999,
    oldPrice: 18999,
    category: "gadgets",
    image: "https://images.unsplash.com/photo-1526170375885-4d8ecf77b99f?w=400&h=300&fit=crop",
    badge: "-20%",
    rating: 4.7,
    description: "Професійна екшн-камера 5K"
  },
  {
    id: 4,
    title: "Набір косметики Dior",
    price: 3499,
    category: "beauty",
    image: "https://images.unsplash.com/photo-1585565804112-f201f68c48b4?w=400&h=300&fit=crop",
    rating: 4.6,
    description: "Лімітована колекція макіяжу"
  },
  {
    id: 5,
    title: "Ароматизатор для дому Yankee Candle",
    price: 899,
    category: "home",
    image: "https://images.unsplash.com/photo-1602028915047-37269d1a70f5?w=400&h=300&fit=crop",
    rating: 4.5,
    description: "Натуральні ароматичні свічки"
  },
  {
    id: 6,
    title: "Рюкзак Fjallraven Kanken",
    price: 2499,
    category: "fashion",
    image: "https://images.unsplash.com/photo-1553062407-98eeb64c6a62?w=400&h=300&fit=crop",
    badge: "ТОП",
    rating: 4.8,
    description: "Класичний шведський рюкзак"
  },
  {
    id: 7,
    title: "Фітнес-трекер Xiaomi Mi Band 7",
    price: 1299,
    category: "gadgets",
    image: "https://images.unsplash.com/photo-1575311373937-040b8e1fd5b6?w=400&h=300&fit=crop",
    rating: 4.4,
    description: "Доступний фітнес-трекер"
  },
  {
    id: 8,
    title: "Парфуми Chanel No.5",
    price: 4999,
    category: "beauty",
    image: "https://images.unsplash.com/photo-1541643600914-78b084683601?w=400&h=300&fit=crop",
    badge: "ПРЕМІУМ",
    rating: 5.0,
    description: "Легендарний аромат"
  }
];

// ===== ІНІЦІАЛІЗАЦІЯ =====
document.addEventListener('DOMContentLoaded', () => {
  initHeader();
  initCart();
  initCatalog();
  initFilters();
  initMobileMenu();
  updateCartCount();
  
  // Специфічні функції для різних сторінок
  if (document.getElementById('popularGrid')) {
    renderPopularProducts();
  }
  
  if (document.getElementById('checkoutForm')) {
    initCheckout();
  }
  
  if (document.getElementById('contactForm')) {
    initContactForm();
  }
  
  // Рік у футері
  const yearElements = document.querySelectorAll('#year');
  yearElements.forEach(el => el.textContent = new Date().getFullYear());
});

// ===== HEADER ФУНКЦІЇ =====
function initHeader() {
  const header = document.querySelector('.site-header');
  let lastScroll = 0;
  
  window.addEventListener('scroll', () => {
    const currentScroll = window.pageYOffset;
    
    if (currentScroll > 10) {
      header.classList.add('scrolled');
    } else {
      header.classList.remove('scrolled');
    }
    
    lastScroll = currentScroll;
  });
}

// ===== МОБІЛЬНЕ МЕНЮ =====
function initMobileMenu() {
  const burger = document.getElementById('burger');
  const nav = document.getElementById('mainNav');
  const overlay = document.createElement('div');
  overlay.className = 'mobile-overlay';
  document.body.appendChild(overlay);
  
  if (!burger || !nav) return;
  
  burger.addEventListener('click', () => {
    nav.classList.toggle('open');
    overlay.classList.toggle('active');
    document.body.classList.toggle('menu-open');
  });
  
  overlay.addEventListener('click', () => {
    nav.classList.remove('open');
    overlay.classList.remove('active');
    document.body.classList.remove('menu-open');
  });
  
  // Закриття при кліку на посилання
  nav.querySelectorAll('a').forEach(link => {
    link.addEventListener('click', () => {
      nav.classList.remove('open');
      overlay.classList.remove('active');
      document.body.classList.remove('menu-open');
    });
  });
}

// ===== КОШИК =====
function initCart() {
  // Відновлення кошика з localStorage
  cart = JSON.parse(localStorage.getItem('dropmarket_cart')) || [];
}

function addToCart(productId) {
  const product = products.find(p => p.id === productId);
  if (!product) return;
  
  const existingItem = cart.find(item => item.id === productId);
  
  if (existingItem) {
    existingItem.quantity += 1;
  } else {
    cart.push({
      ...product,
      quantity: 1
    });
  }
  
  saveCart();
  updateCartCount();
  showNotification('Товар додано до кошика!', 'success');
  animateCartButton();
}

function removeFromCart(productId) {
  cart = cart.filter(item => item.id !== productId);
  saveCart();
  updateCartCount();
  renderCartItems();
}

function updateQuantity(productId, change) {
  const item = cart.find(item => item.id === productId);
  if (!item) return;
  
  item.quantity += change;
  
  if (item.quantity <= 0) {
    removeFromCart(productId);
  } else {
    saveCart();
    renderCartItems();
  }
  
  updateCartCount();
}

function saveCart() {
  localStorage.setItem('dropmarket_cart', JSON.stringify(cart));
}

function updateCartCount() {
  const count = cart.reduce((sum, item) => sum + item.quantity, 0);
  const cartCountElements = document.querySelectorAll('#cartCount, #cartCountFooter');
  cartCountElements.forEach(el => el.textContent = count);
}

function animateCartButton() {
  const cartBtn = document.getElementById('cartBtn');
  if (!cartBtn) return;
  
  cartBtn.classList.add('animate-pulse');
  setTimeout(() => {
    cartBtn.classList.remove('animate-pulse');
  }, 600);
}

// ===== КАТАЛОГ =====
function initCatalog() {
  const catalogGrid = document.getElementById('catalogGrid');
  if (!catalogGrid) return;
  
  renderProducts();
  initPagination();
}

function renderProducts() {
  const catalogGrid = document.getElementById('catalogGrid');
  if (!catalogGrid) return;
  
  let filteredProducts = [...products];
  
  // Фільтрація по категорії
  if (currentCategory) {
    filteredProducts = filteredProducts.filter(p => p.category === currentCategory);
  }
  
  // Пошук
  if (searchQuery) {
    filteredProducts = filteredProducts.filter(p => 
      p.title.toLowerCase().includes(searchQuery.toLowerCase())
    );
  }
  
  // Сортування
  switch (currentSort) {
    case 'price-low':
      filteredProducts.sort((a, b) => a.price - b.price);
      break;
    case 'price-high':
      filteredProducts.sort((a, b) => b.price - a.price);
      break;
    case 'rating':
      filteredProducts.sort((a, b) => b.rating - a.rating);
      break;
  }
  
  // Пагінація
  const startIndex = (currentPage - 1) * itemsPerPage;
  const endIndex = startIndex + itemsPerPage;
  const paginatedProducts = filteredProducts.slice(startIndex, endIndex);
  
  // Оновлення лічильника
  const resultsCount = document.getElementById('resultsCount');
  if (resultsCount) {
    resultsCount.textContent = `Знайдено ${filteredProducts.length} товарів`;
  }
  
  // Рендеринг
  catalogGrid.innerHTML = paginatedProducts.map(product => createProductCard(product)).join('');
  
  // Оновлення пагінації
  updatePagination(filteredProducts.length);
}

function createProductCard(product) {
  return `
    <div class="product-card">
      <div class="product-image">
        <img src="${product.image}" alt="${product.title}" loading="lazy">
        ${product.badge ? `<span class="product-badge">${product.badge}</span>` : ''}
      </div>
      <div class="product-info">
        <div class="product-category">${getCategoryName(product.category)}</div>
        <h3 class="product-title">${product.title}</h3>
        <div class="product-rating">
          ${createRatingStars(product.rating)}
          <span class="rating-value">${product.rating}</span>
        </div>
        <div class="product-price">
          ${product.oldPrice ? `<span class="old-price">${formatPrice(product.oldPrice)}</span>` : ''}
          ${formatPrice(product.price)}
        </div>
        <div class="product-actions">
          <button class="btn btn-primary" onclick="addToCart(${product.id})">
            <span>🛒</span>
            <span>В кошик</span>
          </button>
          <button class="btn btn-secondary btn-icon" title="В улюблені">
            <span>❤️</span>
          </button>
        </div>
      </div>
    </div>
  `;
}

function renderPopularProducts() {
  const popularGrid = document.getElementById('popularGrid');
  if (!popularGrid) return;
  
  const popularProducts = products
    .filter(p => p.badge)
    .slice(0, 4);
  
  popularGrid.innerHTML = popularProducts.map(product => createProductCard(product)).join('');
}

// ===== ФІЛЬТРИ =====
function initFilters() {
  // Toggle фільтрів на мобільних
  const filtersToggle = document.getElementById('filtersToggle');
  const filtersContainer = document.getElementById('filtersContainer');
  
  if (filtersToggle && filtersContainer) {
    filtersToggle.addEventListener('click', () => {
      filtersContainer.classList.toggle('show');
      filtersToggle.textContent = filtersContainer.classList.contains('show') 
        ? 'Приховати фільтри' 
        : 'Показати фільтри';
    });
  }
  
  // Пошук
  const searchInput = document.getElementById('search');
  if (searchInput) {
    searchInput.addEventListener('input', debounce((e) => {
      searchQuery = e.target.value;
      currentPage = 1;
      renderProducts();
    }, 300));
  }
  
  // Категорія
  const categorySelect = document.getElementById('category');
  if (categorySelect) {
    categorySelect.addEventListener('change', (e) => {
      currentCategory = e.target.value;
      currentPage = 1;
      renderProducts();
    });
  }
  
  // Швидкі категорії
  const quickCategories = document.querySelectorAll('.quick-category');
  quickCategories.forEach(btn => {
    btn.addEventListener('click', (e) => {
      e.preventDefault();
      currentCategory = btn.dataset.category;
      currentPage = 1;
      
      // Оновлення активної категорії
      quickCategories.forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
      
      renderProducts();
    });
  });
  
  // Сортування
  const sortSelect = document.getElementById('sortBy');
  if (sortSelect) {
    sortSelect.addEventListener('change', (e) => {
      currentSort = e.target.value;
      renderProducts();
    });
  }
  
  // Очистити фільтри
  const clearFilters = document.getElementById('clearFilters');
  if (clearFilters) {
    clearFilters.addEventListener('click', () => {
      currentCategory = '';
      searchQuery = '';
      currentSort = 'popular';
      currentPage = 1;
      
      // Скидання форми
      if (searchInput) searchInput.value = '';
      if (categorySelect) categorySelect.value = '';
      if (sortSelect) sortSelect.value = 'popular';
      
      renderProducts();
    });
  }
}

// ===== ПАГІНАЦІЯ =====
function initPagination() {
  updatePagination(products.length);
}

function updatePagination(totalItems) {
  const pagination = document.getElementById('pagination');
  if (!pagination) return;
  
  const totalPages = Math.ceil(totalItems / itemsPerPage);
  
  if (totalPages <= 1) {
    pagination.style.display = 'none';
    return;
  }
  
  pagination.style.display = 'flex';
  
  let html = '';
  
  // Кнопка "Попередня"
  html += `
    <button class="page-btn" onclick="changePage(${currentPage - 1})" 
            ${currentPage === 1 ? 'disabled' : ''}>
      ←
    </button>
  `;
  
  // Номери сторінок
  for (let i = 1; i <= totalPages; i++) {
    if (
      i === 1 || 
      i === totalPages || 
      (i >= currentPage - 2 && i <= currentPage + 2)
    ) {
      html += `
        <button class="page-btn ${i === currentPage ? 'active' : ''}" 
                onclick="changePage(${i})">
          ${i}
        </button>
      `;
    } else if (i === currentPage - 3 || i === currentPage + 3) {
      html += '<span class="page-dots">...</span>';
    }
  }
  
  // Кнопка "Наступна"
  html += `
    <button class="page-btn" onclick="changePage(${currentPage + 1})" 
            ${currentPage === totalPages ? 'disabled' : ''}>
      →
    </button>
  `;
  
  pagination.innerHTML = html;
}

function changePage(page) {
  currentPage = page;
  renderProducts();
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

// ===== CHECKOUT =====
function initCheckout() {
  renderOrderItems();
  
  const checkoutForm = document.getElementById('checkoutForm');
  if (!checkoutForm) return;
  
  checkoutForm.addEventListener('submit', (e) => {
    e.preventDefault();
    
    const formData = new FormData(checkoutForm);
    const orderData = {
      items: cart,
      total: getCartTotal(),
      customer: {
        name: formData.get('name'),
        phone: formData.get('phone'),
        email: formData.get('email'),
        city: formData.get('city'),
        address: formData.get('address')
      },
      delivery: formData.get('delivery'),
      payment: formData.get('payment'),
      note: formData.get('note'),
      date: new Date().toISOString()
    };
    
    // Тут можна відправити замовлення на сервер
    console.log('Order:', orderData);
    
    // Очищення кошика
    cart = [];
    saveCart();
    
    // Показ повідомлення
    showNotification('Замовлення успішно оформлено! Ми зв\'яжемося з вами найближчим часом.', 'success');
    
    // Перенаправлення
    setTimeout(() => {
      window.location.href = '/';
    }, 2000);
  });
}

function renderOrderItems() {
  const orderItems = document.getElementById('orderItems');
  if (!orderItems) return;
  
  if (cart.length === 0) {
    orderItems.innerHTML = '<p>Кошик порожній</p>';
    return;
  }
  
  orderItems.innerHTML = cart.map(item => `
    <div class="order-item">
      <div class="order-item-info">
        <h4>${item.title}</h4>
        <p>${item.quantity} × ${formatPrice(item.price)}</p>
      </div>
      <div class="order-item-total">
        ${formatPrice(item.price * item.quantity)}
      </div>
    </div>
  `).join('');
  
  // Оновлення загальної суми
  const cartTotal = document.getElementById('cartTotal');
  if (cartTotal) {
    cartTotal.textContent = formatPrice(getCartTotal());
  }
}

function renderCartItems() {
  const cartItems = document.getElementById('cartItems');
  if (!cartItems) return;
  
  if (cart.length === 0) {
    cartItems.innerHTML = `
      <div class="empty-cart">
        <p>Ваш кошик порожній</p>
        <a href="/catalog" class="btn btn-primary">Перейти до каталогу</a>
      </div>
    `;
    return;
  }
  
  cartItems.innerHTML = cart.map(item => `
    <div class="cart-item">
      <img src="${item.image}" alt="${item.title}">
      <div class="cart-item-info">
        <h4>${item.title}</h4>
        <p>${formatPrice(item.price)}</p>
      </div>
      <div class="cart-item-quantity">
        <button onclick="updateQuantity(${item.id}, -1)">-</button>
        <span>${item.quantity}</span>
        <button onclick="updateQuantity(${item.id}, 1)">+</button>
      </div>
      <div class="cart-item-total">
        ${formatPrice(item.price * item.quantity)}
      </div>
      <button class="btn-remove" onclick="removeFromCart(${item.id})">×</button>
    </div>
  `).join('');
  
  // Оновлення підсумку
  updateCartSummary();
}

function updateCartSummary() {
  const subtotal = getCartTotal();
  const shipping = subtotal > 2000 ? 0 : 50;
  const total = subtotal + shipping;
  
  const elements = {
    cartSubtotal: subtotal,
    cartShipping: shipping,
    cartTotal: total
  };
  
  Object.entries(elements).forEach(([id, value]) => {
    const element = document.getElementById(id);
    if (element) {
      element.textContent = formatPrice(value);
    }
  });
}

// ===== CONTACT FORM =====
function initContactForm() {
  const form = document.getElementById('contactForm');
  if (!form) return;
  
  form.addEventListener('submit', (e) => {
    e.preventDefault();
    
    const formData = new FormData(form);
    const data = Object.fromEntries(formData);
    
    // Тут можна відправити дані на сервер
    console.log('Contact form:', data);
    
    // Показ повідомлення
    const message = document.getElementById('contactMessage');
    if (message) {
      message.style.display = 'block';
      message.className = 'contact-message success';
      message.textContent = 'Дякуємо за ваше повідомлення! Ми зв\'яжемося з вами найближчим часом.';
    }
    
    // Очищення форми
    form.reset();
  });
}

// ===== ДОПОМІЖНІ ФУНКЦІЇ =====
function formatPrice(price) {
  return new Intl.NumberFormat('uk-UA', {
    style: 'currency',
    currency: 'UAH',
    minimumFractionDigits: 0
  }).format(price);
}

function getCartTotal() {
  return cart.reduce((sum, item) => sum + (item.price * item.quantity), 0);
}

function getCategoryName(category) {
  const categories = {
    gadgets: '📱 Гаджети',
    beauty: '💄 Краса',
    home: '🏠 Дім і сад',
    fashion: '👗 Мода'
  };
  return categories[category] || category;
}

function createRatingStars(rating) {
  const fullStars = Math.floor(rating);
  const hasHalfStar = rating % 1 !== 0;
  let stars = '';
  
  for (let i = 0; i < fullStars; i++) {
    stars += '⭐';
  }
  
  if (hasHalfStar) {
    stars += '✨';
  }
  
  const emptyStars = 5 - Math.ceil(rating);
  for (let i = 0; i < emptyStars; i++) {
    stars += '☆';
  }
  
  return stars;
}

function showNotification(message, type = 'info') {
  const notification = document.createElement('div');
  notification.className = `notification ${type}`;
  notification.textContent = message;
  
  document.body.appendChild(notification);
  
  // Анімація появи
  setTimeout(() => {
    notification.classList.add('show');
  }, 10);
  
  // Видалення через 3 секунди
  setTimeout(() => {
    notification.classList.remove('show');
    setTimeout(() => {
      notification.remove();
    }, 300);
  }, 3000);
}

function debounce(func, wait) {
  let timeout;
  return function executedFunction(...args) {
    const later = () => {
      clearTimeout(timeout);
      func(...args);
    };
    clearTimeout(timeout);
    timeout = setTimeout(later, wait);
  };
}

// ===== FAQ =====
function toggleFaq(element) {
  const answer = element.nextElementSibling;
  const icon = element.querySelector('.faq-icon');
  
  if (answer.style.maxHeight && answer.style.maxHeight !== '0px') {
    answer.style.maxHeight = '0';
    icon.textContent = '+';
  } else {
    answer.style.maxHeight = answer.scrollHeight + 'px';
    icon.textContent = '−';
  }
}

// ===== THEME TOGGLE =====
function toggleTheme() {
  const currentTheme = document.documentElement.getAttribute('data-theme');
  const newTheme = currentTheme === 'dark' ? 'light' : 'dark';
  
  document.documentElement.setAttribute('data-theme', newTheme);
  localStorage.setItem('dropmarket_theme', newTheme);
}

// Застосування збереженої теми
const savedTheme = localStorage.getItem('dropmarket_theme');
if (savedTheme) {
  document.documentElement.setAttribute('data-theme', savedTheme);
}

// ===== SMOOTH SCROLL =====
document.querySelectorAll('a[href^="#"]').forEach(anchor => {
  anchor.addEventListener('click', function (e) {
    e.preventDefault();
    const target = document.querySelector(this.getAttribute('href'));
    if (target) {
      target.scrollIntoView({
        behavior: 'smooth',
        block: 'start'
      });
    }
  });
});

// ===== LAZY LOADING IMAGES =====
if ('IntersectionObserver' in window) {
  const imageObserver = new IntersectionObserver((entries, observer) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        const img = entry.target;
        img.src = img.dataset.src;
        img.classList.add('loaded');
        observer.unobserve(img);
      }
    });
  });

  document.querySelectorAll('img[data-src]').forEach(img => {
    imageObserver.observe(img);
  });
}

<!DOCTYPE html>
<html lang="uk">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>DropMarket — Сучасний дропшипінг маркетплейс</title>
  <meta name="description" content="Найкращий дропшипінг маркетплейс України. Тисячі товарів, швидка доставка, вигідні ціни.">
  <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>🛒</text></svg>">
  
  <style>
    /* Вставте сюди CSS код з dropmarket_style_css артефакту */
    
    /* Додаткові стилі для цієї сторінки */
    .hero-pattern {
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      bottom: 0;
      background-image: 
        radial-gradient(circle at 20% 80%, rgba(255,255,255,0.1) 0%, transparent 50%),
        radial-gradient(circle at 80% 20%, rgba(255,255,255,0.1) 0%, transparent 50%),
        radial-gradient(circle at 40% 40%, rgba(255,255,255,0.05) 0%, transparent 50%);
    }
    
    .animate-pulse {
      animation: pulse 0.6s cubic-bezier(0.4, 0, 0.6, 1);
    }
    
    .notification {
      position: fixed;
      bottom: 2rem;
      right: 2rem;
      background: white;
      padding: 1rem 1.5rem;
      border-radius: 0.75rem;
      box-shadow: 0 10px 25px -5px rgb(0 0 0 / 0.1);
      transform: translateX(400px);
      transition: transform 0.3s ease;
      z-index: 1070;
    }
    
    .notification.show {
      transform: translateX(0);
    }
    
    .notification.success {
      border-left: 4px solid #10b981;
    }
    
    .notification.error {
      border-left: 4px solid #ef4444;
    }
    
    .mobile-overlay {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      bottom: 0;
      background: rgba(0, 0, 0, 0.5);
      opacity: 0;
      visibility: hidden;
      transition: opacity 0.3s, visibility 0.3s;
      z-index: 1040;
    }
    
    .mobile-overlay.active {
      opacity: 1;
      visibility: visible;
    }
    
    body.menu-open {
      overflow: hidden;
    }
    
    .rating-value {
      font-size: 0.875rem;
      color: #6b7280;
      margin-left: 0.5rem;
    }
    
    .product-rating {
      display: flex;
      align-items: center;
      margin-bottom: 0.5rem;
    }
    
    .old-price {
      text-decoration: line-through;
      color: #9ca3af;
      font-size: 1rem;
      margin-right: 0.5rem;
    }
  </style>
</head>
<body>
  <!-- HEADER -->
  <header class="site-header">
    <div class="container">
      <div class="header-row">
        <a href="index.html" class="logo">
          <span>🛒</span>
          <span>DropMarket</span>
        </a>

        <nav class="nav" id="mainNav" aria-label="Головна навігація">
          <a href="index.html" class="nav-link is-active">Головна</a>
          <a href="catalog.html" class="nav-link">Каталог</a>
          <a href="pricing.html" class="nav-link">Тарифи</a>
          <a href="about.html" class="nav-link">Про нас</a>
          <a href="contact.html" class="nav-link">Контакти</a>
        </nav>

        <div class="header-actions">
          <a href="cart.html" class="cart-btn" id="cartBtn" aria-label="Кошик">
            🛒 <span id="cartCount">0</span>
          </a>
          <button class="burger" id="burger" aria-label="Меню" aria-expanded="false">☰</button>
        </div>
      </div>
    </div>
  </header>

  <!-- HERO SECTION -->
  <section class="hero">
    <div class="hero-pattern"></div>
    <div class="container">
      <div class="text-center">
        <h1>Дропшипінг без зайвого клопоту</h1>
        <p>Підключайте найкращих постачальників, імпортуйте товари одним кліком та приймайте замовлення. Все в одному сучасному інтерфейсі.</p>
        
        <div class="hero-cta">
          <a href="catalog.html" class="btn btn-primary">🚀 Переглянути каталог</a>
          <a href="pricing.html" class="btn btn-secondary">💰 Тарифи</a>
        </div>
        
        <div class="hero-stats">
          <div class="stat-item">
            <div class="stat-number">50К+</div>
            <div class="stat-label">Товарів</div>
          </div>
          <div class="stat-item">
            <div class="stat-number">1200+</div>
            <div class="stat-label">Постачальників</div>
          </div>
          <div class="stat-item">
            <div class="stat-number">98%</div>
            <div class="stat-label">Задоволених клієнтів</div>
          </div>
          <div class="stat-item">
            <div class="stat-number">24/7</div>
            <div class="stat-label">Підтримка</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- FEATURES SECTION -->
  <section class="section">
    <div class="container">
      <h2 class="text-center">Чому обирають <span class="text-gradient">DropMarket</span>?</h2>
      
      <div class="features-grid">
        <div class="feature-card">
          <div class="feature-icon">⚡</div>
          <h3>Швидкий старт</h3>
          <p>Запускайте свій магазин за 5 хвилин. Без складної інтеграції та технічних знань.</p>
        </div>
        
        <div class="feature-card">
          <div class="feature-icon">🔗</div>
          <h3>Автоматична синхронізація</h3>
          <p>Ціни, залишки та описи товарів оновлюються автоматично в режимі реального часу.</p>
        </div>
        
        <div class="feature-card">
          <div class="feature-icon">💳</div>
          <h3>Зручні платежі</h3>
          <p>Приймайте оплату через Liqpay, Wayforpay, Portmone та інші популярні сервіси.</p>
        </div>
        
        <div class="feature-card">
          <div class="feature-icon">📦</div>
          <h3>Логістика</h3>
          <p>Інтеграція з Новою Поштою, Укрпоштою та міжнародними службами доставки.</p>
        </div>
        
        <div class="feature-card">
          <div class="feature-icon">📊</div>
          <h3>Аналітика</h3>
          <p>Детальна статистика продажів, прибутковості та поведінки покупців.</p>
        </div>
        
        <div class="feature-card">
          <div class="feature-icon">🛡️</div>
          <h3>Безпека</h3>
          <p>SSL-шифрування, захист персональних даних та безпечні транзакції.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- POPULAR PRODUCTS -->
  <section class="section" style="background: white;">
    <div class="container">
      <div class="text-center">
        <h2>🔥 Популярні товари</h2>
        <p style="color: #6b7280; margin-bottom: 3rem;">Найбільш затребувані товари цього місяця</p>
      </div>
      
      <div class="grid" id="popularGrid" aria-live="polite">
        <!-- JavaScript заповнить товари -->
      </div>
      
      <div class="text-center" style="margin-top: 3rem;">
        <a href="catalog.html" class="btn btn-secondary">Переглянути весь каталог →</a>
      </div>
    </div>
  </section>

  <!-- CATEGORIES -->
  <section class="section">
    <div class="container">
      <h2 class="text-center">Популярні категорії</h2>
      
      <div class="categories-grid">
        <a href="catalog.html?category=gadgets" class="category-card">
          <div class="category-icon">📱</div>
          <h3>Гаджети</h3>
          <p>Смартфони, навушники, аксесуари</p>
        </a>
        
        <a href="catalog.html?category=beauty" class="category-card">
          <div class="category-icon">💄</div>
          <h3>Краса</h3>
          <p>Косметика, парфуми, догляд</p>
        </a>
        
        <a href="catalog.html?category=home" class="category-card">
          <div class="category-icon">🏠</div>
          <h3>Дім і сад</h3>
          <p>Декор, кухонні приладди, інструменти</p>
        </a>
        
        <a href="catalog.html?category=fashion" class="category-card">
          <div class="category-icon">👗</div>
          <h3>Мода</h3>
          <p>Одяг, взуття, аксесуари</p>
        </a>
      </div>
    </div>
  </section>

  <!-- CTA SECTION -->
  <section class="cta-section">
    <div class="container">
      <div class="cta-content">
        <h2>Готові почати?</h2>
        <p>Приєднуйтесь до тисяч успішних дропшиперів вже сьогодні</p>
        <div class="cta-buttons">
          <a href="catalog.html" class="btn btn-primary">Почати продавати</a>
          <a href="contact.html" class="btn btn-secondary" style="background: white; color: var(--primary);">Зв'язатися з нами</a>
        </div>
      </div>
    </div>
  </section>

  <!-- FOOTER -->
  <footer class="site-footer">
    <div class="container">
      <div class="footer-grid">
        <div class="footer-column">
          <div class="logo logo-footer">DropMarket</div>
          <p>Сучасний європейський дропшипінг-маркетплейс. Підключення найкращих постачальників і швидкий старт вашого бізнесу.</p>
          <div class="social-links">
            <a href="#" aria-label="Facebook">📘</a>
            <a href="#" aria-label="Instagram">📷</a>
            <a href="#" aria-label="Twitter">🐦</a>
            <a href="#" aria-label="LinkedIn">💼</a>
          </div>
        </div>
        
        <div class="footer-column">
          <h4>Розділи</h4>
          <ul class="list">
            <li><a href="catalog.html">Каталог товарів</a></li>
            <li><a href="pricing.html">Тарифи та ціни</a></li>
            <li><a href="about.html">Про компанію</a></li>
            <li><a href="contact.html">Контакти</a></li>
          </ul>
        </div>
        
        <div class="footer-column">
          <h4>Підтримка</h4>
          <ul class="list">
            <li><a href="docs.html">Документація</a></li>
            <li><a href="faq.html">Часті питання</a></li>
            <li><a href="policy.html">Політика конфіденційності</a></li>
            <li><a href="terms.html">Умови користування</a></li>
          </ul>
        </div>
        
        <div class="footer-column">
          <h4>Контакти</h4>
          <div class="contact-info">
            <div class="contact-item">
              <span>📞</span>
              <a href="tel:+380443334455">+38 (044) 333-44-55</a>
            </div>
            <div class="contact-item">
              <span>✉️</span>
              <a href="mailto:support@dropmarket.ua">support@dropmarket.ua</a>
            </div>
            <div class="contact-item">
              <span>📍</span>
              <span>Чернівці, вул. Вірменська, 20</span>
            </div>
          </div>
        </div>
      </div>
      
      <div class="footer-bottom">
        <div>
          <span id="year">2025</span> DropMarket. Всі права захищені.</span>
        </div>
        <div>
          <a href="cart.html">🛒 Кошик: <span id="cartCountFooter">0</span></a>
        </div>
      </div>
    </div>
  </footer>

  <script>
    // Вставте сюди JavaScript код з dropmarket_app_js артефакту
  </script>
</body>
</html>

<!DOCTYPE html>
<html lang="uk">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Тарифи — DropMarket</title>
  <meta name="description" content="Вигідні тарифи для дропшипінгу від DropMarket. Оберіть план, який підходить для вашого бізнесу.">
  <link rel="stylesheet" href="assets/css/style.css" />
  <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>🛒</text></svg>">
</head>
<body>
  <!-- HEADER -->
  <header class="site-header">
    <div class="container header-row">
      <a class="logo" href="index.html">DropMarket</a>
      <nav class="nav" id="mainNav" aria-label="Головна навігація">
        <a href="index.html" class="nav-link">Головна</a>
        <a href="catalog.html" class="nav-link">Каталог</a>
        <a href="pricing.html" class="nav-link is-active">Тарифи</a>
        <a href="about.html" class="nav-link">Про нас</a>
        <a href="contact.html" class="nav-link">Контакти</a>
      </nav>
      <div class="header-actions">
        <a href="cart.html" class="cart-btn" id="cartBtn">🛒 <span id="cartCount">0</span></a>
        <button class="burger" id="burger" aria-label="Меню">&#9776;</button>
      </div>
    </div>
  </header>

  <!-- HERO СЕКЦІЯ -->
  <section class="pricing-hero">
    <div class="container">
      <h1>💰 Тарифи та ціни</h1>
      <p class="hero-subtitle">Оберіть план, який ідеально підходить для вашого бізнесу. Без прихованих платежів, з можливістю зміни в будь-який час.</p>
      
      <!-- ПЕРЕМИКАЧ ПЕРІОДУ -->
      <div class="billing-toggle">
        <span class="billing-label">Щомісяця</span>
        <label class="toggle-switch">
          <input type="checkbox" id="billingToggle">
          <span class="toggle-slider"></span>
        </label>
        <span class="billing-label">
          Щорічно 
          <span class="discount-badge">-20%</span>
        </span>
      </div>
    </div>
  </section>

  <!-- ТАРИФНІ ПЛАНИ -->
  <section class="container section">
    <div class="pricing-grid">
      <!-- Cards (заповнені як раніше) -->
      <div class="pricing-card">
        <div class="plan-header">
          <div class="plan-name">Starter</div>
          <div class="plan-description">Ідеально для початку</div>
          <div class="plan-price">
            <span class="price-amount" data-monthly="0" data-yearly="0">0</span>
            <span class="price-currency">₴</span>
            <span class="price-period">/міс</span>
          </div>
          <div class="price-note">Назавжди безкоштовно</div>
        </div>
        <div class="plan-features">
          <div class="feature-item"><span class="feature-icon">✅</span><span>До 50 товарів</span></div>
          <div class="feature-item"><span class="feature-icon">✅</span><span>Базова аналітика</span></div>
          <div class="feature-item"><span class="feature-icon">✅</span><span>Email підтримка</span></div>
          <div class="feature-item"><span class="feature-icon">✅</span><span>1 інтернет-магазин</span></div>
          <div class="feature-item"><span class="feature-icon">❌</span><span>Автоматичний імпорт</span></div>
        </div>
        <button class="plan-button btn">🚀 Почати безкоштовно</button>
      </div>

      <div class="pricing-card popular">
        <div class="popular-badge">Найпопулярніший</div>
        <div class="plan-header">
          <div class="plan-name">Business</div>
          <div class="plan-description">Для зростаючого бізнесу</div>
          <div class="plan-price">
            <span class="price-amount" data-monthly="999" data-yearly="799">999</span>
            <span class="price-currency">₴</span>
            <span class="price-period">/міс</span>
          </div>
          <div class="price-note">Все, що потрібно для успіху</div>
        </div>
        <div class="plan-features">
          <div class="feature-item"><span class="feature-icon">✅</span><span>До 5,000 товарів</span></div>
          <div class="feature-item"><span class="feature-icon">✅</span><span>Розширена аналітика</span></div>
        </div>
        <button class="plan-button btn">💼 Обрати Business</button>
      </div>

      <div class="pricing-card">
        <div class="plan-header">
          <div class="plan-name">Enterprise</div>
          <div class="plan-description">Для великого бізнесу</div>
          <div class="plan-price">
            <span class="price-amount" data-monthly="2499" data-yearly="1999">2499</span>
            <span class="price-currency">₴</span>
            <span class="price-period">/міс</span>
          </div>
          <div class="price-note">Максимальні можливості</div>
        </div>
        <div class="plan-features">
          <div class="feature-item"><span class="feature-icon">✅</span><span>Необмежена кількість товарів</span></div>
        </div>
        <button class="plan-button btn btn-outline">🏢 Зв'язатися з продажами</button>
      </div>
    </div>
  </section>

  <!-- Порівняння та ін. (зберегли структуру) -->
  <section class="container section">
    <h2 class="text-center">📊 Детальне порівняння планів</h2>
    <div class="comparison-table-container">
      <table class="comparison-table">
        <thead>
          <tr><th>Функції</th><th>Starter</th><th>Business</th><th>Enterprise</th></tr>
        </thead>
        <tbody>
          <tr><td>Кількість товарів</td><td>До 50</td><td>До 5,000</td><td>Необмежено</td></tr>
          <tr><td>Комісія з продажів</td><td>3%</td><td>2%</td><td>1%</td></tr>
        </tbody>
      </table>
    </div>
  </section>

  <footer class="site-footer">
    <div class="container footer-grid">
      <div class="footer-column">
        <div class="logo logo-footer">DropMarket</div>
        <p>Сучасний європейський дропшипінг-маркетплейс з прозорими тарифами.</p>
      </div>
      <div class="footer-column">
        <h4>Розділи</h4>
        <ul class="list">
          <li><a href="catalog.html">Каталог товарів</a></li>
          <li><a href="pricing.html" class="is-active">Тарифи та ціни</a></li>
          <li><a href="about.html">Про компанію</a></li>
          <li><a href="contact.html">Контакти</a></li>
        </ul>
      </div>
      <div class="footer-column">
        <h4>Підтримка</h4>
        <ul class="list">
          <li><a href="docs.html">Документація</a></li>
          <li><a href="faq.html">Часті питання</a></li>
          <li><a href="policy.html">Політика</a></li>
          <li><a href="terms.html">Умови</a></li>
        </ul>
      </div>
      <div class="footer-column">
        <h4>Контакти</h4>
        <div class="contact-info">
          <div class="contact-item"><span>📞</span><a href="tel:+380443334455">+38 (044) 333-44-55</a></div>
          <div class="contact-item"><span>✉️</span><a href="mailto:support@dropmarket.ua">support@dropmarket.ua</a></div>
        </div>
      </div>
    </div>
    <div class="container footer-bottom">
      <span>© <span id="year">2025</span> DropMarket. Всі права захищені.</span>
      <a href="cart.html">🛒 Кошик: <span id="cartCountFooter">0</span></a>
    </div>
  </footer>

  <script src="assets/js/app.js"></script>
  <script>
    // Перемикач періоду оплати: простий і захищений
    (function() {
      const billingToggle = document.getElementById('billingToggle');
      if (!billingToggle) return;
      const priceAmounts = document.querySelectorAll('.price-amount');
      billingToggle.addEventListener('change', function() {
        const isYearly = this.checked;
        priceAmounts.forEach(priceElement => {
          const monthlyPrice = priceElement.dataset.monthly;
          const yearlyPrice = priceElement.dataset.yearly;
          priceElement.textContent = isYearly ? yearlyPrice : monthlyPrice;
        });
        document.querySelectorAll('.price-period').forEach(period => {
          period.textContent = isYearly ? '/рік' : '/міс';
        });
      });
    })();
  </script>
</body>
</html>

<!DOCTYPE html>
<html lang="uk">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Контакти — DropMarket</title>
  <meta name="description" content="Зв'яжіться з командою DropMarket. Телефон, email, адреса офісу та форма зворотного зв'язку.">
  <link rel="stylesheet" href="assets/css/style.css" />
  <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>🛒</text></svg>">
</head>
<body>
  <!-- HEADER -->
  <header class="site-header">
    <div class="container header-row">
      <a class="logo" href="index.html">DropMarket</a>
      <nav class="nav" id="mainNav" aria-label="Головна навігація">
        <a href="index.html" class="nav-link">Головна</a>
        <a href="catalog.html" class="nav-link">Каталог</a>
        <a href="pricing.html" class="nav-link">Тарифи</a>
        <a href="about.html" class="nav-link">Про нас</a>
        <a href="contact.html" class="nav-link is-active">Контакти</a>
      </nav>
      <div class="header-actions">
        <a href="cart.html" class="cart-btn" id="cartBtn">🛒 <span id="cartCount">0</span></a>
        <button class="burger" id="burger" aria-label="Меню">&#9776;</button>
      </div>
    </div>
  </header>

  <!-- HERO СЕКЦІЯ -->
  <section class="contact-hero">
    <div class="container">
      <h1>📞 Контакти</h1>
      <p class="hero-subtitle">Маєте питання? Ми завжди готові допомогти! Зв'яжіться з нами будь-яким зручним способом.</p>
    </div>
  </section>

  <!-- КОНТАКТНА ІНФОРМАЦІЯ -->
  <section class="container section">
    <div class="contact-layout">
      
      <!-- КОНТАКТНІ КАРТКИ -->
      <div class="contact-cards">
        <div class="contact-card">
          <div class="contact-icon">📞</div>
          <h3>Телефон</h3>
          <div class="contact-details">
            <a href="tel:+380443334455">+38 (044) 333-44-55</a>
            <a href="tel:+380673334455">+38 (067) 333-44-55</a>
          </div>
          <div class="contact-hours">Пн-Пт: 9:00-18:00<br>Сб-Нд: 10:00-16:00</div>
        </div>

        <div class="contact-card">
          <div class="contact-icon">✉️</div>
          <h3>Email</h3>
          <div class="contact-details">
            <a href="mailto:support@dropmarket.ua">support@dropmarket.ua</a>
            <a href="mailto:sales@dropmarket.ua">sales@dropmarket.ua</a>
          </div>
          <div class="contact-hours">Відповідаємо протягом 2 годин</div>
        </div>

        <div class="contact-card">
          <div class="contact-icon">📍</div>
          <h3>Адреса</h3>
          <div class="contact-details">
            <span>м. Чернівці, вул. Вірменська, 20</span>
            <span>Офіс 501, 5 поверх</span>
          </div>
          <div class="contact-hours">Пн-Пт: 9:00-18:00</div>
        </div>

        <div class="contact-card">
          <div class="contact-icon">💬</div>
          <h3>Онлайн чат</h3>
          <div class="contact-details">
            <button class="btn btn-outline" id="openChat">Почати чат</button>
          </div>
          <div class="contact-hours">24/7 онлайн підтримка</div>
        </div>
      </div>

      <!-- ФОРМА ЗВОРОТНОГО ЗВ'ЯЗКУ -->
      <div class="contact-form-section">
        <div class="form-container">
          <h2>💌 Напишіть нам</h2>
          <p>Заповніть форму, і ми зв'яжемося з вами найближчим часом</p>

          <form class="contact-form" id="contactForm">
            <div class="form-row">
              <div class="form-group">
                <label for="name">Ім'я *</label>
                <input type="text" id="name" name="name" required>
              </div>
              <div class="form-group">
                <label for="email">Email *</label>
                <input type="email" id="email" name="email" required>
              </div>
            </div>

            <div class="form-row">
              <div class="form-group">
                <label for="phone">Телефон</label>
                <input type="tel" id="phone" name="phone" placeholder="+380 XX XXX XX XX">
              </div>
              <div class="form-group">
                <label for="subject">Тема</label>
                <select id="subject" name="subject">
                  <option value="">Оберіть тему</option>
                  <option value="general">Загальні питання</option>
                  <option value="support">Технічна підтримка</option>
                  <option value="partnership">Партнерство</option>
                  <option value="complaint">Скарга</option>
                  <option value="suggestion">Пропозиція</option>
                </select>
              </div>
            </div>

            <div class="form-group">
              <label for="message">Повідомлення *</label>
              <textarea id="message" name="message" rows="5" placeholder="Опишіть ваше питання детально..." required></textarea>
            </div>

            <div class="form-group">
              <label class="checkbox-label">
                <input type="checkbox" id="agreeContact" required>
                <span class="checkmark"></span>
                Я погоджуюся з <a href="policy.html" target="_blank">політикою конфіденційності</a> *
              </label>
            </div>

            <button type="submit" class="btn btn-success submit-btn">
              📤 Надіслати повідомлення
            </button>
          </form>

          <div id="contactMessage" class="contact-message" style="display: none;"></div>
        </div>
      </div>
    </div>
  </section>

  <!-- MAP, FAQ, SOCIAL ... (закриті теги та секції) -->
  <section class="map-section">
    <div class="container">
      <h2 class="text-center">🗺️ Як нас знайти</h2>
      <div class="map-container">
        <div id="map" class="contact-map" style="height:300px; background:#e6e9ef;"></div>
        <div class="map-overlay">
          <div class="map-info">
            <h3>DropMarket Office</h3>
            <p>📍 м. Чернівці, вул. Вірменська, 20<br>🏢 Офіс 501, 5 поверх</p>
            <a href="https://goo.gl/maps/example" target="_blank" class="btn btn-outline">📍 Відкрити в Google Maps</a>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section class="container section">
    <h2 class="text-center">❓ Часті питання</h2>
    <div class="faq-container">
      <div class="faq-item">
        <div class="faq-question" onclick="toggleFaq(this)">
          <span>Як швидко ви відповідаєте на запити?</span>
          <span class="faq-icon">+</span>
        </div>
        <div class="faq-answer" style="max-height:0; overflow:hidden; transition:max-height 250ms ease;">
          <p>Ми відповідаємо на всі запити протягом 2 годин у робочий час (пн-пт 9:00-18:00).</p>
        </div>
      </div>
      <!-- Додаткові питання можна додати тут -->
    </div>
  </section>

  <!-- FOOTER -->
  <footer class="site-footer">
    <div class="container footer-grid">
      <div class="footer-column">
        <div class="logo logo-footer">DropMarket</div>
        <p>Сучасний європейський дропшипінг-маркетплейс.</p>
      </div>
      <div class="footer-column">
        <h4>Розділи</h4>
        <ul class="list">
          <li><a href="catalog.html">Каталог</a></li>
          <li><a href="pricing.html">Тарифи</a></li>
          <li><a href="about.html">Про нас</a></li>
          <li><a href="contact.html" class="is-active">Контакти</a></li>
        </ul>
      </div>
      <div class="footer-column">
        <h4>Підтримка</h4>
        <ul class="list">
          <li><a href="docs.html">Документи</a></li>
          <li><a href="faq.html">FAQ</a></li>
          <li><a href="policy.html">Політика</a></li>
          <li><a href="terms.html">Умови</a></li>
        </ul>
      </div>
      <div class="footer-column">
        <h4>Контакти</h4>
        <div class="contact-info">
          <div class="contact-item"><span>📞</span><a href="tel:+380443334455">+38 (044) 333-44-55</a></div>
          <div class="contact-item"><span>✉️</span><a href="mailto:support@dropmarket.ua">support@dropmarket.ua</a></div>
        </div>
      </div>
    </div>
    <div class="container footer-bottom">
      <span>© <span id="year">2025</span> DropMarket</span>
      <a href="cart.html">🛒 Кошик: <span id="cartCountFooter">0</span></a>
    </div>
  </footer>

  <script src="assets/js/app.js"></script>
</body>
</html>

<!DOCTYPE html>
<html lang="uk">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Оформлення замовлення — DropMarket</title>
  <meta name="description" content="Оформлення замовлення на DropMarket. Введіть доставку та оплату.">
  <link rel="stylesheet" href="assets/css/style.css" />
  <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>🛒</text></svg>">
</head>
<body>
  <header class="site-header">
    <div class="container header-row">
      <a class="logo" href="index.html">DropMarket</a>
      <nav class="nav" id="mainNav" aria-label="Головна навігація">
        <a href="index.html" class="nav-link">Головна</a>
        <a href="catalog.html" class="nav-link">Каталог</a>
        <a href="pricing.html" class="nav-link">Тарифи</a>
        <a href="about.html" class="nav-link">Про нас</a>
        <a href="contact.html" class="nav-link">Контакти</a>
      </nav>
      <div class="header-actions">
        <a href="cart.html" class="cart-btn" id="cartBtn">🛒 <span id="cartCount">0</span></a>
        <button class="burger" id="burger" aria-label="Меню">&#9776;</button>
      </div>
    </div>
  </header>

  <main class="container section">
    <h1>Оформлення замовлення</h1>

    <div class="checkout-layout">
      <section class="checkout-form-section">
        <form id="checkoutForm" class="checkout-form">
          <div class="form-section">
            <h3>Інформація покупця</h3>
            <div class="form-row">
              <div class="form-group">
                <label for="name">Ім'я *</label>
                <input id="name" name="name" required />
              </div>
              <div class="form-group">
                <label for="phone">Телефон *</label>
                <input id="phone" name="phone" type="tel" required />
              </div>
            </div>
            <div class="form-row">
              <div class="form-group">
                <label for="email">Email *</label>
                <input id="email" name="email" type="email" required />
              </div>
              <div class="form-group">
                <label for="city">Місто</label>
                <input id="city" name="city" />
              </div>
            </div>
          </div>

          <div class="form-section">
            <h3>Доставка</h3>
            <div class="delivery-options">
              <label class="delivery-option">
                <input type="radio" name="delivery" value="nova" checked />
                <div class="option-content">
                  <div class="option-header"><div class="option-title">Нова Пошта</div><div class="option-price">Безкоштовно</div></div>
                  <div class="option-description">Доставка 1-3 дні</div>
                </div>
              </label>

              <label class="delivery-option">
                <input type="radio" name="delivery" value="ukr" />
                <div class="option-content">
                  <div class="option-header"><div class="option-title">Укрпошта</div><div class="option-price">50 ₴</div></div>
                  <div class="option-description">Доставка 3-7 днів</div>
                </div>
              </label>
            </div>

            <div class="delivery-address">
              <label for="address">Адреса доставки</label>
              <input id="address" name="address" />
            </div>
          </div>

          <div class="form-section">
            <h3>Оплата</h3>
            <div class="payment-options">
              <label class="payment-option">
                <input type="radio" name="payment" value="card" checked />
                <div class="option-content"><div class="option-title">Карткою</div><div class="option-description">Інтернет-оплата</div></div>
              </label>
              <label class="payment-option">
                <input type="radio" name="payment" value="cod" />
                <div class="option-content"><div class="option-title">Накладений платіж</div><div class="option-description">Оплата при отриманні</div></div>
              </label>
            </div>
          </div>

          <div class="form-section">
            <h3>Примітка</h3>
            <textarea name="note" rows="3" placeholder="Додаткові побажання"></textarea>
          </div>

          <button type="submit" class="btn checkout-btn">Оформити замовлення</button>
        </form>
      </section>

      <aside class="order-summary-section">
        <div class="order-summary" aria-live="polite">
          <h3>Підсумок замовлення</h3>
          <div class="order-items" id="orderItems">
            <!-- JS наповнить товари замовлення -->
          </div>
          <div class="order-totals">
            <div class="total-row"><span>Сума:</span><strong id="cartTotal">0 ₴</strong></div>
          </div>
          <button class="btn btn-success checkout-btn" onclick="document.getElementById('checkoutForm').requestSubmit()">Оплатити</button>
        </div>
      </aside>
    </div>
  </main>

  <footer class="site-footer">
    <div class="container footer-grid">
      <div class="footer-column">
        <div class="logo logo-footer">DropMarket</div>
        <p>Сучасний європейський дропшипінг-маркетплейс.</p>
      </div>
      <div class="footer-column">
        <h4>Розділи</h4>
        <ul class="list">
          <li><a href="catalog.html">Каталог</a></li>
          <li><a href="pricing.html">Тарифи</a></li>
          <li><a href="about.html">Про нас</a></li>
          <li><a href="contact.html">Контакти</a></li>
        </ul>
      </div>
      <div class="footer-column">
        <h4>Підтримка</h4>
        <ul class="list">
          <li><a href="docs.html">Документи</a></li>
          <li><a href="faq.html">FAQ</a></li>
        </ul>
      </div>
      <div class="footer-column">
        <h4>Контакти</h4>
        <div class="contact-info">
          <div class="contact-item"><span>📞</span><a href="tel:+380443334455">+38 (044) 333-44-55</a></div>
          <div class="contact-item"><span>✉️</span><a href="mailto:support@dropmarket.ua">support@dropmarket.ua</a></div>
        </div>
      </div>
    </div>
    <div class="container footer-bottom">
      <span>© <span id="year">2025</span> DropMarket</span>
      <a href="cart.html">🛒 Кошик: <span id="cartCountFooter">0</span></a>
    </div>
  </footer>

  <script src="assets/js/app.js"></script>
</body>
</html>


<!DOCTYPE html>
<html lang="uk">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Каталог товарів — DropMarket</title>
  <meta name="description" content="Великий вибір товарів для дропшипінгу. Гаджети, краса, дім і сад, мода за найкращими цінами.">
  <link rel="stylesheet" href="assets/css/style.css" />
  <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>🛒</text></svg>">
</head>
<body>
  <!-- HEADER -->
  <header class="site-header">
    <div class="container header-row">
      <a class="logo" href="index.html">DropMarket</a>
      <nav class="nav" id="mainNav" aria-label="Головна навігація">
        <a href="index.html" class="nav-link">Головна</a>
        <a href="catalog.html" class="nav-link is-active">Каталог</a>
        <a href="pricing.html" class="nav-link">Тарифи</a>
        <a href="about.html" class="nav-link">Про нас</a>
        <a href="contact.html" class="nav-link">Контакти</a>
      </nav>
      <div class="header-actions">
        <a href="cart.html" class="cart-btn" id="cartBtn">🛒 <span id="cartCount">0</span></a>
        <button class="burger" id="burger" aria-label="Меню">&#9776;</button>
      </div>
    </div>
  </header>

  <!-- HERO КАТАЛОГУ -->
  <section class="catalog-hero">
    <div class="container">
      <h1>🛍️ Каталог товарів</h1>
      <p>Понад 50,000 товарів від перевірених постачальників</p>
    </div>
  </section>

  <!-- ФІЛЬТРИ -->
  <section class="container">
    <div class="filters-section">
      <div class="filters-header">
        <h2>🔍 Пошук і фільтри</h2>
        <button class="filters-toggle" id="filtersToggle">Показати фільтри</button>
      </div>
      
      <div class="filters" id="filtersContainer">
        <div class="filter-group">
          <label for="search">Пошук товарів</label>
          <input type="search" id="search" placeholder="Введіть назву товару..." />
        </div>
        
        <div class="filter-group">
          <label for="category">Категорія</label>
          <select id="category">
            <option value="">Усі категорії</option>
            <option value="gadgets">📱 Гаджети</option>
            <option value="beauty">💄 Краса</option>
            <option value="home">🏠 Дім і сад</option>
            <option value="fashion">👗 Мода</option>
          </select>
        </div>
        
        <div class="filter-group">
          <label for="priceRange">Діапазон цін</label>
          <select id="priceRange">
            <option value="">Будь-яка ціна</option>
            <option value="0-500">До 500 ₴</option>
            <option value="500-1500">500 - 1,500 ₴</option>
            <option value="1500-5000">1,500 - 5,000 ₴</option>
            <option value="5000+">Від 5,000 ₴</option>
          </select>
        </div>
        
        <div class="filter-group">
          <label for="sortBy">Сортування</label>
          <select id="sortBy">
            <option value="popular">Популярні</option>
            <option value="price-low">Ціна: від низької</option>
            <option value="price-high">Ціна: від високої</option>
            <option value="rating">Рейтинг</option>
            <option value="newest">Нові товари</option>
          </select>
        </div>
        
        <div class="filter-group">
          <button class="btn btn-outline" id="clearFilters">Очистити фільтри</button>
        </div>
      </div>
    </div>
  </section>

  <!-- РЕЗУЛЬТАТИ -->
  <main class="container section">
    <div class="catalog-header">
      <div class="results-info">
        <span id="resultsCount">Завантаження...</span>
      </div>
      <div class="view-toggle">
        <button class="view-btn active" data-view="grid" title="Сітка">⊞</button>
        <button class="view-btn" data-view="list" title="Список">☰</button>
      </div>
    </div>

    <!-- КАТЕГОРІЇ ШВИДКОГО ДОСТУПУ -->
    <div class="quick-categories">
      <a href="#" class="quick-category active" data-category="">Всі</a>
      <a href="#" class="quick-category" data-category="gadgets">📱 Гаджети</a>
      <a href="#" class="quick-category" data-category="beauty">💄 Краса</a>
      <a href="#" class="quick-category" data-category="home">🏠 Дім</a>
      <a href="#" class="quick-category" data-category="fashion">👗 Мода</a>
    </div>

    <!-- СІТКА ТОВАРІВ -->
    <div class="catalog-grid grid" id="catalogGrid" aria-live="polite">
      <!-- JS намалює товари -->
    </div>

    <!-- ЗАВАНТАЖЕННЯ БІЛЬШЕ -->
    <div class="load-more-section">
      <button class="btn btn-outline" id="loadMore" style="display: none;">Завантажити ще</button>
    </div>

    <!-- ПАГІНАЦІЯ -->
    <div class="pagination" id="pagination" role="navigation" aria-label="Пагінація">
      <!-- JS створить пагінацію -->
    </div>
  </main>

  <!-- FOOTER -->
  <footer class="site-footer">
    <div class="container footer-grid">
      <div class="footer-column">
        <div class="logo logo-footer">DropMarket</div>
        <p>Сучасний європейський дропшипінг-маркетплейс.</p>
      </div>
      <div class="footer-column">
        <h4>Розділи</h4>
        <ul class="list">
          <li><a href="catalog.html" class="is-active">Каталог</a></li>
          <li><a href="pricing.html">Тарифи</a></li>
          <li><a href="about.html">Про нас</a></li>
          <li><a href="contact.html">Контакти</a></li>
        </ul>
      </div>
      <div class="footer-column">
        <h4>Підтримка</h4>
        <ul class="list">
          <li><a href="docs.html">Документи</a></li>
          <li><a href="faq.html">FAQ</a></li>
          <li><a href="policy.html">Політика</a></li>
          <li><a href="terms.html">Умови</a></li>
        </ul>
      </div>
      <div class="footer-column">
        <h4>Контакти</h4>
        <div class="contact-info">
          <div class="contact-item">
            <span>📞</span>
            <a href="tel:+380000000000">+38 (000) 000-00-00</a>
          </div>
          <div class="contact-item">
            <span>✉️</span>
            <a href="mailto:support@dropmarket.ua">support@dropmarket.ua</a>
          </div>
        </div>
      </div>
    </div>
    <div class="container footer-bottom">
      <span>© <span id="year">2025</span> DropMarket</span>
      <a href="cart.html">🛒 Кошик: <span id="cartCountFooter">0</span></a>
    </div>
  </footer>

  <script src="assets/js/app.js"></script>
</body>
</html>

<!DOCTYPE html>
<html lang="uk">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Про нас — DropMarket</title>
  <meta name="description" content="DropMarket - провідний дропшипінг маркетплейс України. Дізнайтеся більше про нашу місію, цінності та команду.">
  <link rel="stylesheet" href="assets/css/style.css" />
  <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>🛒</text></svg>">
</head>
<body>
  <!-- HEADER -->
  <header class="site-header">
    <div class="container header-row">
      <a class="logo" href="index.html">DropMarket</a>
      <nav class="nav" id="mainNav" aria-label="Головна навігація">
        <a href="index.html" class="nav-link">Головна</a>
        <a href="catalog.html" class="nav-link">Каталог</a>
        <a href="pricing.html" class="nav-link">Тарифи</a>
        <a href="about.html" class="nav-link is-active">Про нас</a>
        <a href="contact.html" class="nav-link">Контакти</a>
      </nav>
      <div class="header-actions">
        <a href="cart.html" class="cart-btn" id="cartBtn">🛒 <span id="cartCount">0</span></a>
        <button class="burger" id="burger" aria-label="Меню">&#9776;</button>
      </div>
    </div>
  </header>

  <!-- HERO СЕКЦІЯ -->
  <section class="about-hero">
    <div class="container">
      <h1>🚀 Про DropMarket</h1>
      <p class="hero-subtitle">Ми створюємо майбутнє електронної комерції, допомагаючи підприємцям будувати успішний онлайн-бізнес без складнощів та великих інвестицій.</p>
    </div>
  </section>

  <!-- НАША ІСТОРІЯ -->
  <section class="container section">
    <div class="story-section">
      <div class="story-content">
        <h2>📖 Наша історія</h2>
        <p>DropMarket був заснований у 2020 році групою ентузіастів електронної комерції, які бачили потребу в простому та доступному рішенні для дропшипінгу в Україні.</p>
        
        <p>Почавши як невелика команда з 3 осіб, ми зрозуміли основні проблеми підприємців: складність знаходження надійних постачальників, технічні бар'єри створення інтернет-магазинів та відсутність інтегрованих рішень для ведення бізнесу.</p>
        
        <p>Сьогодні DropMarket обслуговує понад <strong>5000+ активних продавців</strong> та працює з <strong>1200+ постачальниками</strong> по всьому світу, допомагаючи створювати успішні онлайн-бізнеси.</p>
      </div>
      <div class="story-image">
        <img src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f?w=600&h=400&fit=crop" alt="Наша команда" class="rounded-image">
      </div>
    </div>
  </section>

  <!-- МІСІЯ ТА ЦІННОСТІ -->
  <section class="values-section">
    <div class="container">
      <h2 class="text-center">🎯 Місія та цінності</h2>
      
      <div class="values-grid">
        <div class="value-card">
          <div class="value-icon">🎯</div>
          <h3>Місія</h3>
          <p>Демократизувати електронну комерцію, роблячи дропшипінг доступним для кожного підприємця, незалежно від технічних знань чи стартового капіталу.</p>
        </div>
        
        <div class="value-card">
          <div class="value-icon">💎</div>
          <h3>Якість</h3>
          <p>Ми співпрацюємо тільки з перевіреними постачальниками та забезпечуємо високу якість товарів і послуг для наших клієнтів.</p>
        </div>
        
        <div class="value-card">
          <div class="value-icon">🤝</div>
          <h3>Довіра</h3>
          <p>Прозорість у всіх процесах, чесні відносини з партнерами та клієнтами - основа нашого довгострокового успіху.</p>
        </div>
        
        <div class="value-card">
          <div class="value-icon">⚡</div>
          <h3>Інновації</h3>
          <p>Ми постійно розвиваємо технології та впроваджуємо нові рішення для покращення досвіду наших користувачів.</p>
        </div>
        
        <div class="value-card">
          <div class="value-icon">🌱</div>
          <h3>Зростання</h3>
          <p>Ми допомагаємо нашим клієнтам масштабувати бізнес та досягати нових висот у електронній комерції.</p>
        </div>
        
        <div class="value-card">
          <div class="value-icon">🛡️</div>
          <h3>Надійність</h3>
          <p>24/7 підтримка, стабільна робота платформи та гарантія безпеки даних наших користувачів.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- СТАТИСТИКА -->
  <section class="stats-section">
    <div class="container">
      <h2 class="text-center">📊 DropMarket у цифрах</h2>
      
      <div class="stats-grid">
        <div class="stat-card">
          <div class="stat-number">5000+</div>
          <div class="stat-label">Активних продавців</div>
          <div class="stat-description">Підприємці, які довіряють нашій платформі</div>
        </div>
        
        <div class="stat-card">
          <div class="stat-number">1200+</div>
          <div class="stat-label">Постачальників</div>
          <div class="stat-description">Перевірені партнери з усього світу</div>
        </div>
        
        <div class="stat-card">
          <div class="stat-number">50К+</div>
          <div class="stat-label">Товарів</div>
          <div class="stat-description">Різноманітний асортимент продукції</div>
        </div>
        
        <div class="stat-card">
          <div class="stat-number">98%</div>
          <div class="stat-label">Задоволеності</div>
          <div class="stat-description">Позитивних відгуків від клієнтів</div>
        </div>
        
        <div class="stat-card">
          <div class="stat-number">24/7</div>
          <div class="stat-label">Підтримка</div>
          <div class="stat-description">Цілодобова допомога користувачам</div>
        </div>
        
        <div class="stat-card">
          <div class="stat-number">99.9%</div>
          <div class="stat-label">Аптайм</div>
          <div class="stat-description">Стабільність роботи платформи</div>
        </div>
      </div>
    </div>
  </section>

  <!-- КОМАНДА -->
  <section class="container section">
    <h2 class="text-center">👥 Наша команда</h2>
    <p class="text-center meta">Познайомтеся з людьми, які роблять DropMarket можливим</p>
    
    <div class="team-grid">
      <div class="team-member">
        <img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=300&h=300&fit=crop&crop=face" alt="Олександр Коваленко" class="member-photo">
        <h3>Олександр Коваленко</h3>
        <div class="member-role">CEO & Засновник</div>
        <p>10+ років досвіду в e-commerce. Візіонер компанії та експерт з розвитку бізнесу.</p>
        <div class="member-social">
          <a href="#" aria-label="LinkedIn">💼</a>
          <a href="#" aria-label="Twitter">🐦</a>
        </div>
      </div>
      
      <div class="team-member">
        <img src="https://images.unsplash.com/photo-1494790108755-2616b612b047?w=300&h=300&fit=crop&crop=face" alt="Марія Петренко" class="member-photo">
        <h3>Марія Петренко</h3>
        <div class="member-role">CTO & Співзасновник</div>
        <p>Технічний лідер з досвідом створення масштабованих e-commerce платформ.</p>
        <div class="member-social">
          <a href="#" aria-label="LinkedIn">💼</a>
          <a href="#" aria-label="GitHub">👨‍💻</a>
        </div>
      </div>
      
      <div class="team-member">
        <img src="https://images.unsplash.com/photo-1472099645785-5658abf4ff4e?w=300&h=300&fit=crop&crop=face" alt="Дмитро Шевченко" class="member-photo">
        <h3>Дмитро Шевченко</h3>
        <div class="member-role">Head of Marketing</div>
        <p>Експерт з digital-маркетингу та розвитку партнерських відносин.</p>
        <div class="member-social">
          <a href="#" aria-label="LinkedIn">💼</a>
          <a href="#" aria-label="Instagram">📷</a>
        </div>
      </div>
      
      <div class="team-member">
        <img src="https://images.unsplash.com/photo-1438761681033-6461ffad8d80?w=300&h=300&fit=crop&crop=face" alt="Анна Іваненко" class="member-photo">
        <h3>Анна Іваненко</h3>
        <div class="member-role">Head of Customer Success</div>
        <p>Лідер з клієнтського сервісу, забезпечує найкращий досвід користувачів.</p>
        <div class="member-social">
          <a href="#" aria-label="LinkedIn">💼</a>
          <a href="#" aria-label="Email">✉️</a>
        </div>
      </div>
    </div>
  </section>

  <!-- ПАРТНЕРИ -->
  <section class="partners-section">
    <div class="container">
      <h2 class="text-center">🤝 Наші партнери</h2>
      <p class="text-center meta">Ми співпрацюємо з провідними компаніями індустрії</p>
      
      <div class="partners-grid">
        <div class="partner-logo">
          <span>🏦 ПриватБанк</span>
        </div>
        <div class="partner-logo">
          <span>📦 Нова Пошта</span>
        </div>
        <div class="partner-logo">
          <span>💳 LiqPay</span>
        </div>
        <div class="partner-logo">
          <span>🚚 УкрПошта</span>
        </div>
        <div class="partner-logo">
          <span>💰 WayForPay</span>
        </div>
        <div class="partner-logo">
          <span>📱 monobank</span>
        </div>
      </div>
    </div>
  </section>

  <!-- CTA СЕКЦІЯ -->
  <section class="cta-section">
    <div class="container">
      <div class="cta-content">
        <h2>Готові приєднатися до DropMarket?</h2>
        <p>Почніть свій успішний дропшипінг бізнес вже сьогодні</p>
        <div class="cta-buttons">
          <a href="catalog.html" class="btn">🚀 Почати продавати</a>
          <a href="contact.html" class="btn btn-outline">💬 Зв'язатися з нами</a>
        </div>
      </div>
    </div>
  </section>

  <!-- FOOTER -->
  <footer class="site-footer">
    <div class="container footer-grid">
      <div class="footer-column">
        <div class="logo logo-footer">DropMarket</div>
        <p>Сучасний європейський дропшипінг-маркетплейс. Створюємо майбутнє електронної комерції разом з вами.</p>
        <div class="social-links">
          <a href="#" aria-label="Facebook">📘</a>
          <a href="#" aria-label="Instagram">📷</a>
          <a href="#" aria-label="Twitter">🐦</a>
          <a href="#" aria-label="LinkedIn">💼</a>
        </div>
      </div>
      
      <div class="footer-column">
        <h4>Розділи</h4>
        <ul class="list">
          <li><a href="catalog.html">Каталог товарів</a></li>
          <li><a href="pricing.html">Тарифи та ціни</a></li>
          <li><a href="about.html" class="is-active">Про компанію</a></li>
          <li><a href="contact.html">Контакти</a></li>
        </ul>
      </div>
      
      <div class="footer-column">
        <h4>Підтримка</h4>
        <ul class="list">
          <li><a href="docs.html">Документація</a></li>
          <li><a href="faq.html">Часті питання</a></li>
          <li><a href="policy.html">Політика конфіденційності</a></li>
          <li><a href="terms.html">Умови користування</a></li>
        </ul>
      </div>
      
      <div class="footer-column">
        <h4>Контакти</h4>
        <div class="contact-info">
          <div class="contact-item">
            <span>📞</span>
            <a href="tel:+380000000000">+38 (000) 000-00-00</a>
          </div>
          <div class="contact-item">
            <span>✉️</span>
            <a href="mailto:support@dropmarket.ua">support@dropmarket.ua</a>
          </div>
          <div class="contact-item">
            <span>📍</span>
            <span>Київ, вул. Хрещатик, 1</span>
          </div>
        </div>
      </div>
    </div>
    
    <div class="container footer-bottom">
      <span>© <span id="year">2025</span> DropMarket. Всі права захищені.</span>
      <a href="cart.html">🛒 Кошик: <span id="cartCountFooter">0</span></a>
    </div>
  </footer>

  <script src="assets/js/app.js"></script>
</body>
</html>


