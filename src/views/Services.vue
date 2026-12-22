<template>
  <div class="services-page">

    <!-- Hero -->
    <div class="page-hero">
      <div class="page-hero-inner">
        <div class="page-hero-label">
          <i class="fa-solid fa-church"></i> Vie de l'Église
        </div>
        <h1>Nos <em>Rassemblements</em></h1>
        <p>
          EEPCM est présente partout dans le monde. Chaque église locale organise ses activités. 
          Découvrez les types de rassemblements communs à toutes nos communautés.
        </p>
      </div>
    </div>

    <!-- Vue d'ensemble -->
    <section class="section">
      <div class="services-overview">
        <div class="services-overview__text">
          <div class="section-label">Organisation</div>
          <h2 class="section-title">Une Vie Commune Structurée</h2>
          <p>
            Quelle que soit votre église EEPCM dans le monde, vous retrouverez les mêmes temps forts 
            qui rythment la vie de la communauté. Ces rassemblements sont le cœur battant de notre foi collective.
          </p>
          <p>
            Les horaires et modalités varient selon chaque église locale. Contactez l'église 
            la plus proche de chez vous pour obtenir les informations précises.
          </p>
          <router-link to="/contact" class="btn btn-primary">
            <i class="fa-solid fa-location-dot"></i> Trouver une église
          </router-link>
        </div>
        <div class="services-overview__visual">
          <div class="week-visual">
            <div class="week-visual__title">Rythme Hebdomadaire Type</div>
            <div class="week-day" v-for="d in weekSchedule" :key="d.day">
              <div class="week-day__label">{{ d.day }}</div>
              <div class="week-day__events">
                <span v-for="ev in d.events" :key="ev" class="week-day__event">{{ ev }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Grille des rassemblements -->
    <section class="section" style="padding-top:0">
      <div class="section-header centered">
        <div class="section-label">Types de Rassemblements</div>
        <h2 class="section-title centered">Ce qui Nous Réunit</h2>
        <p class="section-subtitle centered">
          Ces rassemblements sont communs à toutes les églises EEPCM. 
          Les horaires varient selon les communautés locales.
        </p>
      </div>

      <div class="services-grid">
        <div class="service-card" v-for="srv in services" :key="srv.type">
          <div class="service-card__header">
            <div class="icon-box icon-box-lg" :class="srv.iconClass">
              <i :class="srv.icon"></i>
            </div>
            <div>
              <span class="badge" :class="srv.badgeClass">{{ srv.frequency }}</span>
            </div>
          </div>
          <h3>{{ srv.type }}</h3>
          <p>{{ srv.description }}</p>
          <ul class="service-card__features">
            <li v-for="f in srv.features" :key="f">
              <i class="fa-solid fa-check"></i> {{ f }}
            </li>
          </ul>
          <div class="service-card__footer">
            <i class="fa-solid fa-clock"></i>
            <span>Contactez votre église locale pour les horaires</span>
          </div>
        </div>
      </div>
    </section>

    <!-- Trouver une église -->
    <section class="find-section">
      <div class="find-section__inner">
        <div class="find-section__content">
          <div class="section-label" style="color:rgba(255,255,255,0.9)">Présence mondiale</div>
          <h2 class="section-title" style="color:white">Trouvez une Église EEPCM près de vous</h2>
          <p style="color:rgba(255,255,255,0.78);line-height:1.8;margin-bottom:2rem;font-size:1rem">
            Nous sommes présents dans plus de 50 pays à travers le monde. 
            Quelle que soit votre localisation, une communauté EEPCM est probablement près de vous.
          </p>
          <div class="find-section__points">
            <div class="find-point" v-for="p in findPoints" :key="p">
              <i class="fa-solid fa-check-circle"></i>
              <span>{{ p }}</span>
            </div>
          </div>
          <div style="margin-top:2rem">
            <router-link to="/contact" class="btn btn-primary">
              <i class="fa-solid fa-envelope"></i> Nous contacter
            </router-link>
          </div>
        </div>
        <div class="find-section__visual">
          <div class="globe-visual">
            <svg viewBox="0 0 200 200" fill="none" xmlns="http://www.w3.org/2000/svg">
              <circle cx="100" cy="100" r="90" stroke="white" stroke-width="2" opacity="0.3"/>
              <ellipse cx="100" cy="100" rx="40" ry="90" stroke="white" stroke-width="1.5" opacity="0.25"/>
              <line x1="10" y1="100" x2="190" y2="100" stroke="white" stroke-width="1.5" opacity="0.2"/>
              <line x1="20" y1="65" x2="180" y2="65" stroke="white" stroke-width="1" opacity="0.15"/>
              <line x1="20" y1="135" x2="180" y2="135" stroke="white" stroke-width="1" opacity="0.15"/>
              <!-- Continents simplifiés -->
              <circle cx="75" cy="90" r="18" fill="white" opacity="0.12"/>
              <circle cx="120" cy="80" r="22" fill="white" opacity="0.12"/>
              <circle cx="105" cy="120" r="12" fill="white" opacity="0.1"/>
              <!-- Points de présence -->
              <circle cx="75"  cy="90"  r="4" fill="rgba(255,255,255,0.9)" opacity="0.9"/>
              <circle cx="120" cy="80"  r="4" fill="rgba(255,255,255,0.9)" opacity="0.9"/>
              <circle cx="105" cy="120" r="4" fill="rgba(255,255,255,0.9)" opacity="0.9"/>
              <circle cx="90"  cy="60"  r="3" fill="white"           opacity="0.7"/>
              <circle cx="140" cy="110" r="3" fill="white"           opacity="0.7"/>
              <circle cx="60"  cy="120" r="3" fill="white"           opacity="0.7"/>
            </svg>
            <div class="globe-label">50+ Pays</div>
          </div>
        </div>
      </div>
    </section>

  </div>
</template>

<script>
export default {
  name: 'Services',
  data() {
    return {
      weekSchedule: [
        { day: 'Dimanche',  events: ['Culte principal', 'École du Dimanche'] },
        { day: 'Mercredi',  events: ['Étude Biblique'] },
        { day: 'Vendredi',  events: ['Prière & Jeûne'] },
        { day: 'Samedi',    events: ['Jeunesse', 'Évangélisation'] }
      ],
      services: [
        {
          type: 'Culte du Dimanche',
          icon: 'fa-solid fa-church',
          iconClass: 'icon-box-blue',
          frequency: 'Hebdomadaire',
          badgeClass: 'badge-blue',
          description: "Le service principal de la semaine. Louange, adoration et prédication puissante de la Parole de Dieu pour toute la famille.",
          features: ['Louange et adoration', 'Prédication de la Parole', 'Prière et intercession', 'Sainte Cène (périodiquement)']
        },
        {
          type: 'Étude Biblique',
          icon: 'fa-solid fa-book-open',
          iconClass: 'icon-box-red',
          frequency: 'Hebdomadaire',
          badgeClass: 'badge-red',
          description: "Un moment dédié à l'approfondissement de la Parole de Dieu en petits groupes ou en assemblée pour grandir dans la foi.",
          features: ['Enseignement approfondi', 'Discussion & partage', 'Questions & réponses', 'Application pratique']
        },
        {
          type: 'Prière & Jeûne',
          icon: 'fa-solid fa-hands-praying',
          iconClass: 'icon-box-blue',
          frequency: 'Régulier',
          badgeClass: 'badge-blue',
          description: "Temps de recherche intense de Dieu. Un pilier spirituel de notre église qui génère des percées et des miracles.",
          features: ['Intercession collective', 'Louange prophétique', 'Jeûne communautaire', 'Témoignages & guérisons']
        },
        {
          type: 'Ministère Jeunesse',
          icon: 'fa-solid fa-people-group',
          iconClass: 'icon-box-red',
          frequency: 'Hebdomadaire',
          badgeClass: 'badge-red',
          description: "Un espace pour les jeunes : grandir dans la foi, développer leur leadership et servir Dieu avec excellence.",
          features: ["Enseignement adapté", "Activités & sport", "Formation au leadership", "Évangélisation jeunesse"]
        },
        {
          type: 'École du Dimanche',
          icon: 'fa-solid fa-children',
          iconClass: 'icon-box-blue',
          frequency: 'Hebdomadaire',
          badgeClass: 'badge-blue',
          description: "Enseignement biblique pour les enfants dans un cadre adapté à leur âge et à leur développement spirituel.",
          features: ['Cours bibliques ludiques', 'Chants pour enfants', 'Activités créatives', 'Mémorisation de versets']
        },
        {
          type: 'Évangélisation',
          icon: 'fa-solid fa-bullhorn',
          iconClass: 'icon-box-red',
          frequency: 'Missions',
          badgeClass: 'badge-red',
          description: "Au cœur de notre ADN : aller vers les nations et proclamer l'Évangile de Jésus-Christ sans frontières ni limites.",
          features: ["Évangélisation de rue", "Missions locales & internationales", "Distribution de Bibles", "Croisades d'évangélisation"]
        }
      ],
      findPoints: [
        'Communautés accueillantes & chaleureuses',
        'Enseignement biblique solide et fidèle',
        'Célébrations et cultes réguliers',
        'Encadrement des familles et des jeunes'
      ]
    }
  }
}
</script>

<style scoped>
/* ── Overview ── */
.services-overview {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
}

.services-overview__text {
  display: flex;
  flex-direction: column;
  gap: 1.1rem;
}

.services-overview__text p {
  color: var(--clr-gray-mid);
  line-height: 1.85;
  font-size: 0.98rem;
}

/* Semaine type */
.week-visual {
  background: white;
  border: 1px solid var(--clr-border);
  border-radius: var(--radius-xl);
  padding: 2rem;
  box-shadow: var(--shadow-md);
}

.week-visual__title {
  font-size: 0.8rem;
  font-weight: 800;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--clr-blue);
  margin-bottom: 1.25rem;
  padding-bottom: 0.75rem;
  border-bottom: 1px solid var(--clr-border);
}

.week-day {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 0.75rem 0;
  border-bottom: 1px solid var(--clr-border);
}

.week-day:last-child { border-bottom: none; }

.week-day__label {
  font-size: 0.84rem;
  font-weight: 700;
  color: var(--clr-navy);
  min-width: 80px;
}

.week-day__events {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.week-day__event {
  background: var(--clr-blue-light);
  color: var(--clr-blue);
  font-size: 0.75rem;
  font-weight: 700;
  padding: 0.25rem 0.75rem;
  border-radius: var(--radius-pill);
}

/* ── Grille services ── */
.services-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.5rem;
}

.service-card {
  background: white;
  border: 1px solid var(--clr-border);
  border-radius: var(--radius-lg);
  padding: 2rem;
  display: flex;
  flex-direction: column;
  gap: 0.85rem;
  box-shadow: var(--shadow-sm);
  transition: all var(--transition);
}

.service-card:hover {
  transform: translateY(-6px);
  box-shadow: var(--shadow-lg);
  border-color: transparent;
}

.service-card__header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 0.75rem;
}

.service-card h3 {
  font-size: 1.1rem;
  font-weight: 800;
  color: var(--clr-navy);
}

.service-card > p {
  font-size: 0.88rem;
  color: var(--clr-gray-mid);
  line-height: 1.65;
  flex: 1;
}

.service-card__features {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
}

.service-card__features li {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.84rem;
  color: var(--clr-charcoal);
}

.service-card__features i { color: var(--clr-blue); font-size: 0.8rem; }

.service-card__footer {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.8rem;
  font-weight: 600;
  color: var(--clr-blue);
  padding-top: 0.75rem;
  border-top: 1px solid var(--clr-border);
  margin-top: auto;
}

.service-card__footer i { color: var(--clr-red); }

/* ── Find section ── */
.find-section {
  background: var(--grad-hero);
  margin: 4rem 1.5rem 5rem;
  border-radius: var(--radius-xl);
  overflow: hidden;
  position: relative;
}

.find-section::before {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at 10% 50%, rgba(232,56,79,0.15) 0%, transparent 50%);
}

.find-section__inner {
  position: relative;
  z-index: 1;
  max-width: 1240px;
  margin: 0 auto;
  padding: 4rem 3rem;
  display: grid;
  grid-template-columns: 1fr auto;
  gap: 4rem;
  align-items: center;
}

.find-section__points {
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
}

.find-point {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-size: 0.9rem;
  color: rgba(255,255,255,0.85);
  font-weight: 500;
}

.find-point i { color: rgba(255,255,255,0.9); font-size: 0.9rem; }

/* Globe */
.globe-visual {
  position: relative;
  width: 220px;
  text-align: center;
  animation: float 10s ease-in-out infinite;
}

.globe-visual svg { width: 200px; height: 200px; }

.globe-label {
  font-family: var(--font-heading);
  font-size: 1.5rem;
  font-weight: 800;
  color: rgba(255,255,255,0.9);
  margin-top: 0.75rem;
}

/* ── Responsive ── */
@media (max-width: 1024px) {
  .services-grid { grid-template-columns: repeat(2, 1fr); }
}

@media (max-width: 768px) {
  .services-overview { grid-template-columns: 1fr; gap: 2.5rem; }
  .services-grid      { grid-template-columns: 1fr; }
  .find-section       { margin: 3rem 1rem; border-radius: var(--radius-lg); }
  .find-section__inner { grid-template-columns: 1fr; padding: 2.5rem 2rem; gap: 2.5rem; }
  .find-section__visual { display: flex; justify-content: center; }
}
</style>
