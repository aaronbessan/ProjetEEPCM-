<template>
  <div class="contact-page">

    <!-- Hero -->
    <div class="page-hero">
      <div class="page-hero-inner">
        <div class="page-hero-label">
          <i class="fa-solid fa-envelope"></i> Contact
        </div>
        <h1>Entrons en <em>Contact</em></h1>
        <p>Une question, un besoin de prière, ou l'envie de rejoindre notre famille ? Nous serons ravis de vous répondre.</p>
      </div>
    </div>

    <!-- Section principale -->
    <section class="section">
      <div class="contact-layout">

        <!-- Colonne gauche : infos -->
        <div class="contact-info">
          <div class="section-label">Coordonnées</div>
          <h2 class="section-title">Trouvez-nous<br>où nous joindre</h2>
          <p class="contact-info__intro">
            Que vous soyez membre, visiteur ou simplement curieux, 
            toutes vos questions sont les bienvenues.
          </p>

          <!-- Infos de contact -->
          <div class="contact-info__items">
            <div class="contact-info-item" v-for="item in contactItems" :key="item.label">
              <div class="icon-box icon-box-md" :class="item.iconClass">
                <i :class="item.icon"></i>
              </div>
              <div>
                <strong>{{ item.label }}</strong>
                <p>{{ item.value }}</p>
                <small v-if="item.sub">{{ item.sub }}</small>
              </div>
            </div>
          </div>

          <!-- Horaires -->
          <div class="contact-hours">
            <h4><i class="fa-solid fa-clock"></i> Horaires du Bureau</h4>
            <div class="hours-list">
              <div class="hours-row" v-for="h in hours" :key="h.day">
                <span class="hours-day">{{ h.day }}</span>
                <span class="hours-time" :class="{ 'hours-time--closed': h.closed }">
                  {{ h.time }}
                </span>
              </div>
            </div>
          </div>

          <!-- Réseaux sociaux -->
          <div class="contact-social">
            <h4>Rejoignez la communauté</h4>
            <div class="social-row">
              <a href="#" class="social-item" aria-label="Facebook">
                <span class="social-item__icon" style="background:#1877F2">
                  <svg viewBox="0 0 24 24" fill="white" width="18" height="18"><path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"/></svg>
                </span>
                <span>Facebook</span>
              </a>
              <a href="#" class="social-item" aria-label="YouTube">
                <span class="social-item__icon" style="background:#FF0000">
                  <svg viewBox="0 0 24 24" fill="white" width="18" height="18"><path d="M23.498 6.186a3.016 3.016 0 0 0-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 0 0 .502 6.186C0 8.07 0 12 0 12s0 3.93.502 5.814a3.016 3.016 0 0 0 2.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 0 0 2.122-2.136C24 15.93 24 12 24 12s0-3.93-.502-5.814zM9.545 15.568V8.432L15.818 12l-6.273 3.568z"/></svg>
                </span>
                <span>YouTube</span>
              </a>
              <a href="#" class="social-item" aria-label="WhatsApp">
                <span class="social-item__icon" style="background:#25D366">
                  <svg viewBox="0 0 24 24" fill="white" width="18" height="18"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413Z"/></svg>
                </span>
                <span>WhatsApp</span>
              </a>
            </div>
          </div>
        </div>

        <!-- Colonne droite : formulaire -->
        <div class="contact-form-col">
          <ContactForm />
        </div>

      </div>
    </section>

    <!-- FAQ rapide -->
    <section class="faq-section">
      <div class="faq-section__inner">
        <div class="section-header centered">
          <div class="section-label">FAQ</div>
          <h2 class="section-title centered">Questions Fréquentes</h2>
          <p class="section-subtitle centered">Les réponses aux questions les plus courantes.</p>
        </div>

        <div class="faq-grid">
          <div class="faq-item" v-for="faq in faqs" :key="faq.q" @click="faq.open = !faq.open">
            <div class="faq-item__question">
              <span>{{ faq.q }}</span>
              <i class="fa-solid fa-chevron-down faq-chevron" :class="{ rotated: faq.open }"></i>
            </div>
            <div class="faq-item__answer" v-show="faq.open">
              {{ faq.a }}
            </div>
          </div>
        </div>
      </div>
    </section>

  </div>
</template>

<script>
import ContactForm from '../components/ContactForm.vue'

export default {
  name: 'Contact',
  components: { ContactForm },
  data() {
    return {
      contactItems: [
        {
          icon: 'fa-solid fa-location-dot',
          iconClass: 'icon-box-blue',
          label: 'Siège',
          value: 'Cotonou, Littoral – République du Bénin',
          sub: 'Présents dans 50+ pays'
        },
        {
          icon: 'fa-solid fa-envelope',
          iconClass: 'icon-box-red',
          label: 'Email',
          value: 'contact@eepcm.org',
          sub: 'Réponse sous 48h'
        },
        {
          icon: 'fa-solid fa-phone',
          iconClass: 'icon-box-blue',
          label: 'Téléphone',
          value: '+229 XX XX XX XX',
          sub: 'Du lundi au vendredi, 8h – 18h'
        }
      ],
      hours: [
        { day: 'Lundi – Vendredi', time: '8h00 – 18h00' },
        { day: 'Samedi',           time: '9h00 – 14h00' },
        { day: 'Dimanche',         time: 'Culte – contacter l\'église locale' }
      ],
      faqs: [
        {
          q: 'Comment rejoindre une église EEPCM ?',
          a: 'Contactez-nous via ce formulaire en indiquant votre ville et pays. Nous vous mettrons en relation avec l\'église EEPCM la plus proche de chez vous.',
          open: false
        },
        {
          q: 'Est-ce que je peux visiter une réunion sans être membre ?',
          a: 'Absolument. Toutes nos réunions sont ouvertes à tous. Vous êtes les bienvenus, que vous soyez croyant de longue date ou simplement curieux.',
          open: false
        },
        {
          q: 'Comment puis-je m\'impliquer dans un ministère ?',
          a: 'Consultez notre page Ministères pour découvrir les différentes équipes. Ensuite, contactez-nous et nous vous aiderons à trouver le ministère qui correspond à vos dons.',
          open: false
        },
        {
          q: 'L\'EEPCM propose-t-elle des activités pour les enfants ?',
          a: 'Oui ! L\'École du Dimanche est organisée dans toutes nos églises locales. Les enfants y reçoivent un enseignement biblique adapté à leur âge, dans un cadre bienveillant.',
          open: false
        },
        {
          q: 'Comment suivre les activités en ligne ?',
          a: 'Abonnez-vous à notre newsletter, suivez-nous sur les réseaux sociaux (Facebook, YouTube, Instagram) pour ne manquer aucun événement ni message.',
          open: false
        },
        {
          q: 'Comment faire un don pour soutenir l\'œuvre ?',
          a: 'Pour soutenir l\'œuvre de l\'EEPCM, contactez-nous directement. Nous vous fournirons les informations nécessaires pour votre contribution.',
          open: false
        }
      ]
    }
  }
}
</script>

<style scoped>
/* ── Layout ── */
.contact-layout {
  display: grid;
  grid-template-columns: 1fr 1.3fr;
  gap: 4rem;
  align-items: start;
}

/* ── Infos contact ── */
.contact-info {
  display: flex;
  flex-direction: column;
  gap: 1.75rem;
}

.contact-info__intro {
  color: var(--clr-gray-mid);
  line-height: 1.8;
  font-size: 0.98rem;
}

.contact-info__items {
  display: flex;
  flex-direction: column;
  gap: 1.1rem;
}

.contact-info-item {
  display: flex;
  align-items: flex-start;
  gap: 1.1rem;
  padding: 1.25rem;
  background: white;
  border: 1px solid var(--clr-border);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-sm);
  transition: all var(--transition);
}

.contact-info-item:hover {
  transform: translateX(5px);
  box-shadow: var(--shadow-md);
  border-color: var(--clr-blue);
}

.contact-info-item strong {
  display: block;
  font-size: 0.82rem;
  font-weight: 800;
  color: var(--clr-navy);
  margin-bottom: 2px;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.contact-info-item p {
  font-size: 0.9rem;
  color: var(--clr-charcoal);
  font-weight: 500;
}

.contact-info-item small {
  font-size: 0.78rem;
  color: var(--clr-gray-soft);
}

/* ── Horaires ── */
.contact-hours {
  background: white;
  border: 1px solid var(--clr-border);
  border-radius: var(--radius-lg);
  padding: 1.5rem;
  box-shadow: var(--shadow-sm);
}

.contact-hours h4 {
  font-size: 0.88rem;
  font-weight: 800;
  color: var(--clr-navy);
  margin-bottom: 1rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.contact-hours h4 i { color: var(--clr-blue); }

.hours-list {
  display: flex;
  flex-direction: column;
  gap: 0;
}

.hours-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.6rem 0;
  border-bottom: 1px dashed var(--clr-border);
  font-size: 0.84rem;
}

.hours-row:last-child { border-bottom: none; }

.hours-day  { color: var(--clr-charcoal); font-weight: 600; }
.hours-time { color: var(--clr-blue); font-weight: 700; }
.hours-time--closed { color: var(--clr-gray-soft); font-weight: 500; font-style: italic; font-size: 0.78rem; }

/* ── Réseaux ── */
.contact-social h4 {
  font-size: 0.88rem;
  font-weight: 800;
  color: var(--clr-navy);
  margin-bottom: 0.85rem;
}

.social-row {
  display: flex;
  gap: 0.75rem;
  flex-wrap: wrap;
}

.social-item {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  background: white;
  border: 1px solid var(--clr-border);
  border-radius: var(--radius-md);
  padding: 0.65rem 1rem;
  color: var(--clr-dark);
  font-size: 0.84rem;
  font-weight: 600;
  transition: all 0.25s ease;
  box-shadow: var(--shadow-xs);
}

.social-item:hover {
  transform: translateY(-2px);
  box-shadow: var(--shadow-sm);
}

.social-item__icon {
  width: 32px;
  height: 32px;
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

/* ── FAQ ── */
.faq-section {
  background: var(--clr-bg);
  padding: 5rem 1.5rem;
}

.faq-section__inner {
  max-width: 1240px;
  margin: 0 auto;
}

.faq-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1rem;
}

.faq-item {
  background: white;
  border: 1px solid var(--clr-border);
  border-radius: var(--radius-lg);
  overflow: hidden;
  cursor: pointer;
  transition: all 0.25s ease;
}

.faq-item:hover {
  border-color: var(--clr-blue);
  box-shadow: var(--shadow-sm);
}

.faq-item__question {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  padding: 1.25rem 1.5rem;
  font-size: 0.92rem;
  font-weight: 700;
  color: var(--clr-navy);
}

.faq-chevron {
  font-size: 0.8rem;
  color: var(--clr-blue);
  transition: transform 0.3s ease;
  flex-shrink: 0;
}

.faq-chevron.rotated {
  transform: rotate(180deg);
}

.faq-item__answer {
  padding: 0 1.5rem 1.25rem;
  font-size: 0.88rem;
  color: var(--clr-gray-mid);
  line-height: 1.75;
  border-top: 1px solid var(--clr-border);
  margin-top: -1px;
  padding-top: 1rem;
}

/* ── Responsive ── */
@media (max-width: 960px) {
  .contact-layout { grid-template-columns: 1fr; gap: 2.5rem; }
  .faq-grid       { grid-template-columns: 1fr; }
}

@media (max-width: 480px) {
  .social-row { flex-direction: column; }
}
</style>

