<template>
  <header class="header" :class="{ 'header--scrolled': isScrolled, 'header--open': menuOpen }">
    <div class="header__inner">

      <!-- Logo -->
      <router-link to="/" class="header__logo" @click="closeMenu">
        <div class="logo-mark">
          <img src="/logo.jpg" alt="Logo EEPCM" class="logo-img" />
        </div>
        <div class="logo-text">
          <span class="logo-name">EEPCM</span>
          <span class="logo-tagline">La Parole du Christ</span>
        </div>
      </router-link>

      <!-- Navigation desktop -->
      <nav class="header__nav" aria-label="Navigation principale">
        <ul class="nav-list">
          <li>
            <router-link to="/" class="nav-link" exact-active-class="nav-link--active" @click="closeMenu">
              Accueil
            </router-link>
          </li>
          <li class="has-dropdown">
            <button class="nav-link nav-link--btn" @click="toggleDropdown('eglise')" :class="{ 'nav-link--active': dropdownOpen === 'eglise' }">
              L'Église <i class="fa-solid fa-chevron-down nav-chevron" :class="{ rotated: dropdownOpen === 'eglise' }"></i>
            </button>
            <div class="dropdown" :class="{ 'dropdown--open': dropdownOpen === 'eglise' }">
              <router-link to="/about" class="dropdown-item" @click="closeAll">
                <span class="dropdown-icon"><i class="fa-solid fa-circle-info"></i></span>
                <span>
                  <strong>À Propos</strong>
                  <small>Notre histoire & valeurs</small>
                </span>
              </router-link>
              <router-link to="/ministries" class="dropdown-item" @click="closeAll">
                <span class="dropdown-icon"><i class="fa-solid fa-hands-holding-circle"></i></span>
                <span>
                  <strong>Ministères</strong>
                  <small>Trouvez votre appel</small>
                </span>
              </router-link>
            </div>
          </li>
          <li>
            <router-link to="/services" class="nav-link" active-class="nav-link--active" @click="closeMenu">
              Rassemblements
            </router-link>
          </li>
          <li>
            <router-link to="/events" class="nav-link" active-class="nav-link--active" @click="closeMenu">
              Événements
            </router-link>
          </li>
        </ul>
      </nav>

      <!-- Actions -->
      <div class="header__actions">
        <router-link to="/contact" class="btn-contact" @click="closeMenu">
          <i class="fa-solid fa-envelope"></i>
          <span>Contact</span>
        </router-link>
        <button class="burger" @click="menuOpen = !menuOpen" :aria-expanded="menuOpen" aria-label="Menu">
          <span></span>
          <span></span>
          <span></span>
        </button>
      </div>
    </div>

    <!-- Menu mobile -->
    <div class="mobile-menu" :class="{ 'mobile-menu--open': menuOpen }">
      <ul>
        <li><router-link to="/" @click="closeMenu">Accueil</router-link></li>
        <li><router-link to="/about" @click="closeMenu">À Propos</router-link></li>
        <li><router-link to="/services" @click="closeMenu">Rassemblements</router-link></li>
        <li><router-link to="/events" @click="closeMenu">Événements</router-link></li>
        <li><router-link to="/ministries" @click="closeMenu">Ministères</router-link></li>
        <li><router-link to="/contact" @click="closeMenu" class="mobile-cta">Contactez-nous</router-link></li>
      </ul>
    </div>
  </header>
</template>

<script>
export default {
  name: 'Header',
  data() {
    return {
      isScrolled: false,
      menuOpen: false,
      dropdownOpen: null
    }
  },
  mounted() {
    window.addEventListener('scroll', this.onScroll, { passive: true })
    document.addEventListener('click', this.onClickOutside)
  },
  beforeUnmount() {
    window.removeEventListener('scroll', this.onScroll)
    document.removeEventListener('click', this.onClickOutside)
  },
  methods: {
    onScroll() {
      this.isScrolled = window.scrollY > 60
    },
    closeMenu() {
      this.menuOpen = false
    },
    closeAll() {
      this.menuOpen = false
      this.dropdownOpen = null
    },
    toggleDropdown(key) {
      this.dropdownOpen = this.dropdownOpen === key ? null : key
    },
    onClickOutside(e) {
      if (!this.$el.contains(e.target)) {
        this.dropdownOpen = null
      }
    }
  }
}
</script>

<style scoped>
/* ── Wrapper ── */
.header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  background: rgba(255, 255, 255, 0.92);
  backdrop-filter: blur(20px);
  border-bottom: 1px solid transparent;
  transition: all 0.35s cubic-bezier(0.4, 0, 0.2, 1);
}

.header--scrolled {
  background: rgba(255, 255, 255, 0.98);
  border-bottom-color: var(--clr-border);
  box-shadow: 0 2px 20px rgba(13, 27, 62, 0.08);
}

.header__inner {
  max-width: 1240px;
  margin: 0 auto;
  padding: 0 1.5rem;
  height: 72px;
  display: flex;
  align-items: center;
  gap: 2rem;
}

/* ── Logo ── */
.header__logo {
  display: flex;
  align-items: center;
  gap: 0.85rem;
  text-decoration: none;
  flex-shrink: 0;
}

.logo-mark {
  width: 46px;
  height: 46px;
  background: white;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 2px 10px rgba(212,43,43,0.25), 0 0 0 2px rgba(212,43,43,0.15);
  transition: transform 0.3s ease;
  overflow: hidden;
}

.logo-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 12px;
}

.header__logo:hover .logo-mark {
  transform: rotate(-3deg) scale(1.05);
}

.logo-mark svg {
  width: 28px;
  height: 28px;
}

.logo-text {
  display: flex;
  flex-direction: column;
  line-height: 1;
}

.logo-name {
  font-size: 1.3rem;
  font-weight: 900;
  color: var(--clr-blue);
  letter-spacing: -0.5px;
}

.logo-tagline {
  font-size: 0.72rem;
  font-weight: 600;
  color: var(--clr-red);
  letter-spacing: 0.03em;
  margin-top: 2px;
}

/* ── Nav desktop ── */
.header__nav {
  flex: 1;
  display: flex;
  justify-content: center;
}

.nav-list {
  display: flex;
  align-items: center;
  gap: 0.25rem;
}

.nav-link {
  color: var(--clr-charcoal);
  font-size: 0.93rem;
  font-weight: 600;
  padding: 0.55rem 1rem;
  border-radius: 8px;
  transition: all 0.25s ease;
  position: relative;
  display: inline-flex;
  align-items: center;
  gap: 0.3rem;
}

.nav-link--btn {
  background: none;
  border: none;
  cursor: pointer;
  font-family: var(--font-body);
}

.nav-link:hover {
  background: var(--clr-blue-light);
  color: var(--clr-blue);
}

/* Lien actif : soulignement discret, pas de fond coloré */
.nav-link--active {
  color: var(--clr-red);
  font-weight: 700;
  background: transparent;
  position: relative;
}

.nav-link--active::after {
  content: '';
  position: absolute;
  bottom: 4px;
  left: 1rem;
  right: 1rem;
  height: 2px;
  background: var(--clr-red);
  border-radius: 2px;
}

.nav-chevron {
  font-size: 0.65rem;
  transition: transform 0.3s ease;
}

.nav-chevron.rotated {
  transform: rotate(180deg);
}

/* ── Dropdown ── */
.has-dropdown {
  position: relative;
}

.dropdown {
  position: absolute;
  top: calc(100% + 10px);
  left: 50%;
  transform: translateX(-50%) translateY(8px);
  background: white;
  border-radius: 16px;
  border: 1px solid var(--clr-border);
  box-shadow: var(--shadow-lg);
  min-width: 260px;
  opacity: 0;
  visibility: hidden;
  transition: all 0.25s ease;
  overflow: hidden;
}

.dropdown--open {
  opacity: 1;
  visibility: visible;
  transform: translateX(-50%) translateY(0);
}

.dropdown-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem 1.25rem;
  color: var(--clr-charcoal);
  transition: background 0.2s ease;
  text-decoration: none;
}

.dropdown-item:hover {
  background: var(--clr-bg);
}

.dropdown-icon {
  width: 40px;
  height: 40px;
  background: var(--clr-blue-light);
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--clr-blue);
  font-size: 1rem;
  flex-shrink: 0;
  transition: all 0.25s ease;
}

.dropdown-item:hover .dropdown-icon {
  background: var(--grad-blue);
  color: white;
}

.dropdown-item strong {
  display: block;
  font-size: 0.9rem;
  font-weight: 700;
  color: var(--clr-navy);
}

.dropdown-item small {
  font-size: 0.78rem;
  color: var(--clr-gray-mid);
}

/* ── Actions ── */
.header__actions {
  display: flex;
  align-items: center;
  gap: 1rem;
  flex-shrink: 0;
}

.btn-contact {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.65rem 1.5rem;
  background: var(--grad-red);
  color: white;
  border-radius: var(--radius-pill);
  font-size: 0.88rem;
  font-weight: 700;
  box-shadow: var(--shadow-red);
  transition: all 0.3s ease;
  text-decoration: none;
}

.btn-contact:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 28px rgba(232, 56, 79, 0.42);
}

/* ── Burger ── */
.burger {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 8px;
  border-radius: 8px;
  transition: background 0.2s ease;
}

.burger:hover {
  background: var(--clr-blue-light);
}

.burger span {
  display: block;
  width: 24px;
  height: 2.5px;
  background: var(--clr-navy);
  border-radius: 2px;
  transition: all 0.3s ease;
}

.header--open .burger span:nth-child(1) {
  transform: translateY(7.5px) rotate(45deg);
}

.header--open .burger span:nth-child(2) {
  opacity: 0;
  transform: scaleX(0);
}

.header--open .burger span:nth-child(3) {
  transform: translateY(-7.5px) rotate(-45deg);
}

/* ── Menu mobile ── */
.mobile-menu {
  display: none;
  flex-direction: column;
  background: white;
  border-top: 1px solid var(--clr-border);
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.4s ease;
}

.mobile-menu--open {
  max-height: 600px;
}

.mobile-menu ul {
  padding: 1rem 1.5rem 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.mobile-menu a {
  display: block;
  padding: 0.85rem 1rem;
  color: var(--clr-charcoal);
  font-weight: 600;
  border-radius: 10px;
  transition: all 0.2s ease;
  font-size: 0.95rem;
}

.mobile-menu a:hover {
  background: var(--clr-blue-light);
  color: var(--clr-blue);
}

.mobile-menu .mobile-cta {
  background: var(--grad-red);
  color: white;
  text-align: center;
  margin-top: 0.5rem;
  box-shadow: var(--shadow-red);
}

/* ── Responsive ── */
@media (max-width: 1024px) {
  .has-dropdown { display: none; }
}

@media (max-width: 860px) {
  .header__nav { display: none; }
  .burger { display: flex; }
  .mobile-menu { display: flex; }
  .btn-contact span { display: none; }
  .btn-contact { padding: 0.65rem 1rem; }
}

@media (max-width: 480px) {
  .logo-tagline { display: none; }
  .header__inner { gap: 1rem; }
}
</style>
