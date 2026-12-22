<template>
  <footer class="footer">
    <!-- Vague de transition -->
    <div class="footer-wave" aria-hidden="true">
      <svg viewBox="0 0 1440 80" fill="none" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="none">
        <path d="M0,40 C240,80 480,0 720,40 C960,80 1200,0 1440,40 L1440,80 L0,80 Z" fill="#0D1B3E"/>
      </svg>
    </div>

    <div class="footer__inner">
      <div class="footer__grid">

        <!-- Brand -->
        <div class="footer__brand">
          <div class="footer__logo">
            <div class="footer-logo-mark">
              <img src="/logo.jpg" alt="Logo EEPCM" class="footer-logo-img" />
            </div>
            <div>
              <div class="footer-logo-name">EEPCM</div>
              <div class="footer-logo-tagline">La Parole du Christ</div>
            </div>
          </div>
          <p class="footer__desc">
            Église d'Évangélisation – La Parole du Christ au Monde. Une communauté chrétienne présente sur tous les continents, animée par la foi et l'amour de Dieu.
          </p>
          <div class="footer__verse">
            <i class="fa-solid fa-cross"></i>
            <span>"Allez, faites de toutes les nations des disciples…" — Matthieu 28:19</span>
          </div>
          <!-- Réseaux sociaux -->
          <div class="footer__social">
            <a href="#" class="social-btn" aria-label="Facebook">
              <svg viewBox="0 0 24 24" fill="currentColor"><path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"/></svg>
            </a>
            <a href="#" class="social-btn" aria-label="YouTube">
              <svg viewBox="0 0 24 24" fill="currentColor"><path d="M23.498 6.186a3.016 3.016 0 0 0-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 0 0 .502 6.186C0 8.07 0 12 0 12s0 3.93.502 5.814a3.016 3.016 0 0 0 2.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 0 0 2.122-2.136C24 15.93 24 12 24 12s0-3.93-.502-5.814zM9.545 15.568V8.432L15.818 12l-6.273 3.568z"/></svg>
            </a>
            <a href="#" class="social-btn" aria-label="Instagram">
              <svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 0C8.74 0 8.333.015 7.053.072 5.775.132 4.905.333 4.14.63c-.789.306-1.459.717-2.126 1.384S.935 3.35.63 4.14C.333 4.905.131 5.775.072 7.053.012 8.333 0 8.74 0 12s.015 3.667.072 4.947c.06 1.277.261 2.148.558 2.913.306.788.717 1.459 1.384 2.126.667.666 1.336 1.079 2.126 1.384.766.296 1.636.499 2.913.558C8.333 23.988 8.74 24 12 24s3.667-.015 4.947-.072c1.277-.06 2.148-.262 2.913-.558.788-.306 1.459-.718 2.126-1.384.666-.667 1.079-1.335 1.384-2.126.296-.765.499-1.636.558-2.913.06-1.28.072-1.687.072-4.947s-.015-3.667-.072-4.947c-.06-1.277-.262-2.149-.558-2.913-.306-.789-.718-1.459-1.384-2.126C21.319 1.347 20.651.935 19.86.63c-.765-.297-1.636-.499-2.913-.558C15.667.012 15.26 0 12 0zm0 2.16c3.203 0 3.585.016 4.85.071 1.17.055 1.805.249 2.227.415.562.217.96.477 1.382.896.419.42.679.819.896 1.381.164.422.36 1.057.413 2.227.057 1.266.07 1.646.07 4.85s-.015 3.585-.074 4.85c-.061 1.17-.256 1.805-.421 2.227-.224.562-.479.96-.899 1.382-.419.419-.824.679-1.38.896-.42.164-1.065.36-2.235.413-1.274.057-1.649.07-4.859.07-3.211 0-3.586-.015-4.859-.074-1.171-.061-1.816-.256-2.236-.421-.569-.224-.96-.479-1.379-.899-.421-.419-.69-.824-.9-1.38-.165-.42-.359-1.065-.42-2.235-.045-1.26-.061-1.649-.061-4.844 0-3.196.016-3.586.061-4.861.061-1.17.255-1.814.42-2.234.21-.57.479-.96.9-1.381.419-.419.81-.689 1.379-.898.42-.166 1.051-.361 2.221-.421 1.275-.045 1.65-.06 4.859-.06l.045.03zm0 3.678c-3.405 0-6.162 2.76-6.162 6.162 0 3.405 2.76 6.162 6.162 6.162 3.405 0 6.162-2.76 6.162-6.162 0-3.405-2.76-6.162-6.162-6.162zM12 16c-2.21 0-4-1.79-4-4s1.79-4 4-4 4 1.79 4 4-1.79 4-4 4zm7.846-10.405c0 .795-.646 1.44-1.44 1.44-.795 0-1.44-.646-1.44-1.44 0-.794.646-1.439 1.44-1.439.793-.001 1.44.645 1.44 1.439z"/></svg>
            </a>
            <a href="#" class="social-btn" aria-label="WhatsApp">
              <svg viewBox="0 0 24 24" fill="currentColor"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413Z"/></svg>
            </a>
          </div>
        </div>

        <!-- Navigation -->
        <div class="footer__col">
          <h4 class="footer__col-title">Navigation</h4>
          <ul class="footer__links">
            <li><router-link to="/"><i class="fa-solid fa-house"></i> Accueil</router-link></li>
            <li><router-link to="/about"><i class="fa-solid fa-circle-info"></i> À Propos</router-link></li>
            <li><router-link to="/services"><i class="fa-solid fa-church"></i> Rassemblements</router-link></li>
            <li><router-link to="/events"><i class="fa-solid fa-calendar-days"></i> Événements</router-link></li>
            <li><router-link to="/ministries"><i class="fa-solid fa-hands-holding-circle"></i> Ministères</router-link></li>
            <li><router-link to="/contact"><i class="fa-solid fa-envelope"></i> Contact</router-link></li>
          </ul>
        </div>

        <!-- Contact -->
        <div class="footer__col">
          <h4 class="footer__col-title">Contact</h4>
          <ul class="footer__contact-list">
            <li>
              <span class="footer__contact-icon"><i class="fa-solid fa-location-dot"></i></span>
              <div>
                <strong>Siège</strong>
                <p>Cotonou, Littoral – Bénin</p>
              </div>
            </li>
            <li>
              <span class="footer__contact-icon"><i class="fa-solid fa-envelope"></i></span>
              <div>
                <strong>Email</strong>
                <p>contact@eepcm.org</p>
              </div>
            </li>
            <li>
              <span class="footer__contact-icon"><i class="fa-solid fa-phone"></i></span>
              <div>
                <strong>Téléphone</strong>
                <p>Contactez votre église locale</p>
              </div>
            </li>
          </ul>
        </div>

        <!-- Newsletter -->
        <div class="footer__col">
          <h4 class="footer__col-title">Newsletter</h4>
          <p class="footer__newsletter-desc">Recevez nos actualités, événements et messages d'encouragement.</p>
          <form class="footer__newsletter" @submit.prevent="subscribe">
            <div class="newsletter-wrap">
              <input type="email" v-model="email" placeholder="votre@email.com" required aria-label="Email newsletter" />
              <button type="submit" aria-label="S'abonner">
                <i class="fa-solid fa-paper-plane"></i>
              </button>
            </div>
            <p v-if="subscribed" class="newsletter-ok">
              <i class="fa-solid fa-circle-check"></i> Merci pour votre inscription !
            </p>
          </form>
          <div class="footer__promise">
            <i class="fa-solid fa-shield-halved"></i>
            <span>Pas de spam. Désabonnement à tout moment.</span>
          </div>
        </div>

      </div>

      <!-- Bottom bar -->
      <div class="footer__bottom">
        <p>© {{ currentYear }} EEPCM – Église d'Évangélisation La Parole du Christ au Monde. Tous droits réservés.</p>
        <p>Conçu avec <i class="fa-solid fa-heart" style="color:#E8384F"></i> pour la gloire de Dieu</p>
      </div>
    </div>
  </footer>
</template>

<script>
export default {
  name: 'Footer',
  data() {
    return {
      email: '',
      subscribed: false
    }
  },
  computed: {
    currentYear() {
      return new Date().getFullYear()
    }
  },
  methods: {
    subscribe() {
      if (this.email) {
        this.subscribed = true
        this.email = ''
        setTimeout(() => { this.subscribed = false }, 5000)
      }
    }
  }
}
</script>

<style scoped>
/* ── Wrapper ── */
.footer {
  background: var(--clr-navy);
  color: rgba(255,255,255,0.82);
  position: relative;
  margin-top: 5rem;
}

/* ── Vague ── */
.footer-wave {
  display: block;
  width: 100%;
  overflow: hidden;
  line-height: 0;
  margin-top: -1px;
}

.footer-wave svg {
  display: block;
  width: 100%;
  height: 60px;
}

/* ── Inner ── */
.footer__inner {
  max-width: 1240px;
  margin: 0 auto;
  padding: 3.5rem 1.5rem 2rem;
}

/* ── Grille ── */
.footer__grid {
  display: grid;
  grid-template-columns: 2fr 1fr 1.3fr 1.5fr;
  gap: 3rem;
  margin-bottom: 3rem;
}

/* ── Brand ── */
.footer__logo {
  display: flex;
  align-items: center;
  gap: 0.85rem;
  margin-bottom: 1.25rem;
}

.footer-logo-mark {
  width: 52px;
  height: 52px;
  background: white;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  overflow: hidden;
  box-shadow: 0 2px 10px rgba(0,0,0,0.3);
}

.footer-logo-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 12px;
}

.footer-logo-mark svg {
  width: 28px;
  height: 28px;
}

.footer-logo-name {
  font-size: 1.4rem;
  font-weight: 900;
  color: white;
  letter-spacing: -0.5px;
}

.footer-logo-tagline {
  font-size: 0.72rem;
  font-weight: 600;
  color: rgba(255,255,255,0.55);
  margin-top: 2px;
}

.footer__desc {
  font-size: 0.9rem;
  line-height: 1.8;
  color: rgba(255,255,255,0.65);
  margin-bottom: 1.25rem;
}

.footer__verse {
  display: flex;
  align-items: flex-start;
  gap: 0.75rem;
  background: rgba(255,255,255,0.06);
  border: 1px solid rgba(255,255,255,0.1);
  border-radius: var(--radius-md);
  padding: 1rem 1.25rem;
  font-size: 0.84rem;
  font-style: italic;
  color: rgba(255,255,255,0.75);
  margin-bottom: 1.5rem;
  line-height: 1.6;
}

.footer__verse i {
  color: rgba(255,255,255,0.9);
  font-size: 1.1rem;
  flex-shrink: 0;
  margin-top: 2px;
}

/* ── Réseaux sociaux ── */
.footer__social {
  display: flex;
  gap: 0.75rem;
}

.social-btn {
  width: 42px;
  height: 42px;
  background: rgba(255,255,255,0.08);
  border: 1px solid rgba(255,255,255,0.12);
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: rgba(255,255,255,0.75);
  transition: all 0.3s ease;
}

.social-btn svg { width: 18px; height: 18px; }

.social-btn:hover {
  background: var(--clr-red);
  border-color: var(--clr-red);
  color: white;
  transform: translateY(-4px);
  box-shadow: 0 8px 20px rgba(232,56,79,0.35);
}

/* ── Colonnes ── */
.footer__col-title {
  font-size: 0.8rem;
  font-weight: 800;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: white;
  margin-bottom: 1.25rem;
  position: relative;
  padding-bottom: 0.75rem;
}

.footer__col-title::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 32px;
  height: 2px;
  background: var(--clr-red);
  border-radius: 2px;
}

/* ── Liens nav ── */
.footer__links {
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
}

.footer__links a {
  display: inline-flex;
  align-items: center;
  gap: 0.6rem;
  color: rgba(255,255,255,0.65);
  font-size: 0.9rem;
  font-weight: 500;
  transition: all 0.25s ease;
}

.footer__links a:hover {
  color: white;
  transform: translateX(5px);
}

.footer__links a i {
  width: 16px;
  color: rgba(255,255,255,0.9);
  font-size: 0.8rem;
}

/* ── Contact ── */
.footer__contact-list {
  display: flex;
  flex-direction: column;
  gap: 1.1rem;
}

.footer__contact-list li {
  display: flex;
  align-items: flex-start;
  gap: 0.85rem;
}

.footer__contact-icon {
  width: 36px;
  height: 36px;
  background: rgba(255,255,255,0.08);
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: rgba(255,255,255,0.9);
  font-size: 0.9rem;
  flex-shrink: 0;
  margin-top: 2px;
}

.footer__contact-list strong {
  display: block;
  font-size: 0.82rem;
  font-weight: 700;
  color: white;
  margin-bottom: 2px;
}

.footer__contact-list p {
  font-size: 0.84rem;
  color: rgba(255,255,255,0.6);
  margin: 0;
}

/* ── Newsletter ── */
.footer__newsletter-desc {
  font-size: 0.88rem;
  color: rgba(255,255,255,0.6);
  margin-bottom: 1rem;
  line-height: 1.65;
}

.newsletter-wrap {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 0.75rem;
}

.newsletter-wrap input {
  flex: 1;
  padding: 0.75rem 1rem;
  background: rgba(255,255,255,0.08);
  border: 1px solid rgba(255,255,255,0.15);
  border-radius: var(--radius-md);
  color: white;
  font-family: var(--font-body);
  font-size: 0.88rem;
  transition: all 0.25s ease;
}

.newsletter-wrap input::placeholder {
  color: rgba(255,255,255,0.4);
}

.newsletter-wrap input:focus {
  outline: none;
  border-color: rgba(255,255,255,0.9);
  background: rgba(255,255,255,0.12);
}

.newsletter-wrap button {
  width: 44px;
  height: 44px;
  background: var(--grad-red);
  border: none;
  border-radius: var(--radius-md);
  color: white;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1rem;
  transition: all 0.3s ease;
  flex-shrink: 0;
  box-shadow: var(--shadow-red);
}

.newsletter-wrap button:hover {
  transform: scale(1.08);
}

.newsletter-ok {
  font-size: 0.82rem;
  color: #86efac;
  display: flex;
  align-items: center;
  gap: 0.4rem;
}

.footer__promise {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.78rem;
  color: rgba(255,255,255,0.4);
  margin-top: 0.75rem;
}

.footer__promise i {
  color: rgba(255,255,255,0.9);
}

/* ── Bottom bar ── */
.footer__bottom {
  padding-top: 2rem;
  border-top: 1px solid rgba(255,255,255,0.08);
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.footer__bottom p {
  font-size: 0.82rem;
  color: rgba(255,255,255,0.4);
}

/* ── Responsive ── */
@media (max-width: 1024px) {
  .footer__grid {
    grid-template-columns: 1fr 1fr;
    gap: 2.5rem;
  }
}

@media (max-width: 600px) {
  .footer__grid {
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .footer__bottom {
    flex-direction: column;
    text-align: center;
  }

  .footer__social {
    flex-wrap: wrap;
  }
}
</style>
