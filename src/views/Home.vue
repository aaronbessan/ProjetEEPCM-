<template>
  <div class="home">
    <Hero />

    <!-- ── Bloc Mission flottant ── -->
    <section class="mission-block">
      <div class="mission-block__inner">
        <div class="section-label">Notre Mission</div>
        <h2 class="section-title">Évangéliser. Former. Transformer.</h2>
        <p class="section-subtitle">
          Nous sommes une communauté passionnée par la proclamation de l'Évangile. 
          Notre mission : porter la Parole de Dieu à toutes les nations, former des disciples 
          et transformer des vies par la puissance du Saint-Esprit.
        </p>
        <div class="mission-values">
          <div class="mission-value" v-for="val in values" :key="val.title">
            <div class="icon-box icon-box-md" :class="val.iconClass">
              <i :class="val.icon"></i>
            </div>
            <div>
              <h4>{{ val.title }}</h4>
              <p>{{ val.subtitle }}</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ── Chiffres clés ── -->
    <section class="stats-band">
      <div class="stats-band__inner">
        <div class="stat-item" v-for="stat in impactStats" :key="stat.label">
          <div class="stat-item__value">{{ stat.value }}</div>
          <div class="stat-item__label">
            <i :class="stat.icon"></i>
            {{ stat.label }}
          </div>
        </div>
      </div>
    </section>

    <!-- ── Rassemblements ── -->
    <section class="section">
      <div class="section-header centered">
        <div class="section-label">Vie de l'Église</div>
        <h2 class="section-title centered">Nos Rassemblements</h2>
        <p class="section-subtitle centered">
          Chaque église locale EEPCM organise ses propres rassemblements. 
          Contactez l'église de votre région pour connaître les horaires.
        </p>
      </div>

      <div class="meetings-grid">
        <div class="meeting-card" v-for="m in meetings" :key="m.type">
          <div class="meeting-card__icon">
            <div class="icon-box icon-box-lg icon-box-blue">
              <i :class="m.icon"></i>
            </div>
          </div>
          <div class="meeting-card__body">
            <span class="badge badge-blue">{{ m.frequency }}</span>
            <h3>{{ m.type }}</h3>
            <p>{{ m.description }}</p>
          </div>
          <div class="meeting-card__footer">
            <i class="fa-solid fa-location-dot"></i>
            Contactez votre église locale
          </div>
        </div>
      </div>

      <div class="text-center" style="margin-top:2.5rem">
        <router-link to="/services" class="btn btn-outline">
          Voir tous les rassemblements <i class="fa-solid fa-arrow-right"></i>
        </router-link>
      </div>
    </section>

    <!-- ── Événements à venir ── -->
    <section class="events-section">
      <div class="events-section__inner">
        <div class="section-header">
          <div class="section-label">Agenda</div>
          <h2 class="section-title">Événements à Venir</h2>
          <p class="section-subtitle">Ne manquez pas nos prochaines rencontres spirituelles.</p>
        </div>

        <div class="events-list">
          <EventCard v-for="ev in upcomingEvents" :key="ev.titre" :event="ev" />
        </div>

        <div style="margin-top:2rem">
          <router-link to="/events" class="btn btn-primary">
            Tous les événements <i class="fa-solid fa-arrow-right"></i>
          </router-link>
        </div>
      </div>

      <!-- Aside highlight -->
      <div class="events-section__aside">
        <div class="highlight-card">
          <div class="highlight-card__top">
            <span class="badge badge-red">
              <i class="fa-solid fa-star"></i> Événement phare
            </span>
            <h3>Convention Annuelle EEPCM 2026</h3>
            <p>Trois jours de louange, d'enseignement et de miracles. Un rendez-vous incontournable pour tous les membres de la famille EEPCM dans le monde.</p>
          </div>
          <div class="highlight-card__meta">
            <div class="highlight-meta-item">
              <i class="fa-regular fa-calendar"></i>
              <span>15 – 17 Septembre 2026</span>
            </div>
            <div class="highlight-meta-item">
              <i class="fa-solid fa-location-dot"></i>
              <span>Siège EEPCM – Cotonou</span>
            </div>
          </div>
          <router-link to="/events" class="btn btn-primary" style="width:100%;justify-content:center">
            Voir les détails
          </router-link>
        </div>
      </div>
    </section>

    <!-- ── Ministères aperçu ── -->
    <section class="section">
      <div class="section-header centered">
        <div class="section-label">Servir</div>
        <h2 class="section-title centered">Nos Ministères</h2>
        <p class="section-subtitle centered">Trouvez votre place dans la famille EEPCM et servez selon votre appel.</p>
      </div>

      <div class="ministries-preview">
        <div class="ministry-preview-card" v-for="min in ministriesPreview" :key="min.nom">
          <div class="icon-box icon-box-xl" :class="min.iconClass">
            <i :class="min.icon"></i>
          </div>
          <h4>{{ min.nom }}</h4>
          <p>{{ min.description }}</p>
        </div>
      </div>

      <div class="text-center" style="margin-top:2.5rem">
        <router-link to="/ministries" class="btn btn-outline">
          Découvrir tous les ministères <i class="fa-solid fa-arrow-right"></i>
        </router-link>
      </div>
    </section>

    <!-- ── CTA final ── -->
    <section class="cta-section">
      <div class="cta-section__bg" aria-hidden="true"></div>
      <div class="cta-section__inner">
        <div class="icon-box icon-box-xl" style="background:rgba(255,255,255,0.12);border:2px solid rgba(255,255,255,0.2);margin:0 auto 1.5rem">
          <i class="fa-solid fa-church" style="color:white;font-size:2.4rem"></i>
        </div>
        <h2>Rejoignez Notre Famille</h2>
        <p>Vous cherchez une communauté chrétienne accueillante, vivante et enracinée dans la Parole de Dieu ? Nous vous attendons !</p>
        <div class="cta-section__actions">
          <router-link to="/contact" class="btn btn-primary">
            <i class="fa-solid fa-envelope"></i> Nous Contacter
          </router-link>
          <router-link to="/about" class="btn btn-secondary">
            <i class="fa-solid fa-circle-info"></i> En Savoir Plus
          </router-link>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
import Hero from '../components/Hero.vue'
import EventCard from '../components/EventCard.vue'

export default {
  name: 'Home',
  components: { Hero, EventCard },
  data() {
    return {
      values: [
        { icon: 'fa-solid fa-bible',       iconClass: 'icon-box-blue', title: 'La Parole',   subtitle: 'Fondée sur les Écritures' },
        { icon: 'fa-solid fa-dove',        iconClass: 'icon-box-red',  title: "L'Esprit",    subtitle: 'Guidée par le Saint-Esprit' },
        { icon: 'fa-solid fa-earth-africa',iconClass: 'icon-box-blue', title: 'Le Monde',    subtitle: 'Vision mondiale' },
        { icon: 'fa-solid fa-heart',       iconClass: 'icon-box-red',  title: "L'Amour",     subtitle: 'Animée par l\'amour de Christ' }
      ],
      impactStats: [
        { value: '20+',   icon: 'fa-solid fa-clock-rotate-left', label: 'Ans de mission' },
        { value: '1 000+',icon: 'fa-solid fa-users',             label: 'Membres actifs' },
        { value: '50+',   icon: 'fa-solid fa-earth-africa',      label: 'Pays touchés' },
        { value: '200+',  icon: 'fa-solid fa-graduation-cap',    label: 'Disciples formés' },
        { value: '15+',   icon: 'fa-solid fa-church',            label: 'Églises partenaires' }
      ],
      meetings: [
        { type: 'Culte du Dimanche',   icon: 'fa-solid fa-church',         frequency: 'Hebdomadaire', description: "Service principal de louange, adoration et prédication de la Parole de Dieu." },
        { type: 'Étude Biblique',      icon: 'fa-solid fa-book-open',      frequency: 'Hebdomadaire', description: "Approfondissement de la Parole en groupe pour grandir spirituellement." },
        { type: 'Prière & Jeûne',      icon: 'fa-solid fa-hands-praying',  frequency: 'Régulier',     description: "Temps intense de communion avec Dieu, intercession et recherche de Sa présence." },
        { type: 'Ministère Jeunesse',  icon: 'fa-solid fa-people-group',   frequency: 'Hebdomadaire', description: "Rassemblement dédié aux jeunes pour les ancrer dans la foi et les équiper." }
      ],
      upcomingEvents: [
        { titre: 'Convention Annuelle',    date: '15 Septembre 2026', lieu: 'Siège EEPCM',   description: 'Trois jours de louange, enseignement et miracles',               categorie: 'Convention' },
        { titre: 'Séminaire de Formation', date: '22 Septembre 2026', lieu: 'Centre EEPCM',  description: 'Formation des leaders et responsables de ministères',             categorie: 'Formation' },
        { titre: 'Soirée de Louange',      date: '30 Septembre 2026', lieu: 'Grande Salle',  description: 'Soirée spéciale de louange et adoration avec toutes les chorales', categorie: 'Louange' }
      ],
      ministriesPreview: [
        { nom: 'Évangélisation',   icon: 'fa-solid fa-bullhorn',           iconClass: 'icon-box-red',  description: 'Porter la Bonne Nouvelle aux quatre coins du monde.' },
        { nom: 'Musique & Louange',icon: 'fa-solid fa-music',              iconClass: 'icon-box-blue', description: 'Glorifier Dieu par le chant, les instruments et l\'adoration.' },
        { nom: 'Jeunesse',         icon: 'fa-solid fa-people-group',       iconClass: 'icon-box-red',  description: 'Former et accompagner la jeune génération dans la foi.' },
        { nom: 'Intercession',     icon: 'fa-solid fa-hands-praying',      iconClass: 'icon-box-blue', description: 'Intercéder pour l\'Église, les nations et les familles.' }
      ]
    }
  }
}
</script>

<style scoped>
/* ── Mission — plus de chevauchement avec le hero ── */
.mission-block {
  background: var(--clr-bg);
  padding: 4rem 1.5rem 0;
}

.mission-block__inner {
  max-width: 1240px;
  margin: 0 auto;
  background: white;
  border-radius: var(--radius-xl);
  border: 1px solid var(--clr-border);
  box-shadow: var(--shadow-md);
  padding: 3.5rem;
  position: relative;
  z-index: 1;
}

.mission-values {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1.5rem;
  margin-top: 2.5rem;
}

.mission-value {
  display: flex;
  align-items: flex-start;
  gap: 1rem;
  padding: 1.5rem;
  background: var(--clr-bg);
  border-radius: var(--radius-md);
  border: 1px solid var(--clr-border);
  transition: all var(--transition);
}

.mission-value:hover {
  border-color: var(--clr-blue);
  box-shadow: var(--shadow-md);
  transform: translateY(-4px);
}

.mission-value h4 {
  font-size: 0.95rem;
  font-weight: 800;
  color: var(--clr-navy);
  margin-bottom: 2px;
}

.mission-value p {
  font-size: 0.82rem;
  color: var(--clr-gray-mid);
}

/* ── Stats band ── */
.stats-band {
  background: var(--grad-hero);
  margin: 4rem 1.5rem;
  border-radius: var(--radius-xl);
  overflow: hidden;
  position: relative;
}

.stats-band::before {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at 20% 50%, rgba(232,56,79,0.15) 0%, transparent 50%),
              radial-gradient(circle at 80% 50%, rgba(212,168,67,0.1) 0%, transparent 50%);
}

.stats-band__inner {
  position: relative;
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  padding: 2.5rem;
  gap: 1rem;
}

.stat-item {
  text-align: center;
  padding: 1.5rem 1rem;
  border-right: 1px solid rgba(255,255,255,0.1);
}

.stat-item:last-child {
  border-right: none;
}

.stat-item__value {
  font-family: var(--font-heading);
  font-size: 2.4rem;
  font-weight: 800;
  color: rgba(255,255,255,0.9);
  line-height: 1;
  margin-bottom: 0.5rem;
}

.stat-item__label {
  font-size: 0.82rem;
  font-weight: 600;
  color: rgba(255,255,255,0.75);
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.4rem;
}

.stat-item__label i {
  color: rgba(255,255,255,0.5);
}

/* ── Meetings grid ── */
.meetings-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1.5rem;
  margin-top: 1rem;
}

.meeting-card {
  background: white;
  border: 1px solid var(--clr-border);
  border-radius: var(--radius-lg);
  padding: 1.75rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  box-shadow: var(--shadow-sm);
  transition: all var(--transition);
}

.meeting-card:hover {
  transform: translateY(-6px);
  box-shadow: var(--shadow-lg);
  border-color: transparent;
}

.meeting-card__icon {
  /* Le composant icon-box est centré */
}

.meeting-card__body {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.meeting-card__body h3 {
  font-size: 1.05rem;
  font-weight: 800;
  color: var(--clr-navy);
}

.meeting-card__body p {
  font-size: 0.88rem;
  color: var(--clr-gray-mid);
  line-height: 1.65;
}

.meeting-card__footer {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.8rem;
  font-weight: 600;
  color: var(--clr-blue);
  padding-top: 0.75rem;
  border-top: 1px solid var(--clr-border);
}

.meeting-card__footer i {
  color: var(--clr-red);
}

/* ── Events section ── */
.events-section {
  background: var(--clr-bg);
  padding: 5rem 1.5rem;
  display: grid;
  grid-template-columns: 1fr 400px;
  gap: 3rem;
  max-width: 1240px;
  margin: 0 auto;
}

.events-section__inner {
  display: flex;
  flex-direction: column;
}

.events-list {
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
  flex: 1;
}

/* Carte highlight événement — fond bleu marine, pas rouge sur rouge */
.highlight-card {
  background: var(--clr-navy);
  color: white;
  border-radius: var(--radius-xl);
  padding: 2.25rem;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  position: sticky;
  top: 90px;
  box-shadow: var(--shadow-xl);
}

.highlight-card__top {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.highlight-card__top h3 {
  font-family: var(--font-heading);
  font-size: 1.5rem;
  font-weight: 800;
  line-height: 1.25;
}

.highlight-card__top p {
  font-size: 0.9rem;
  opacity: 0.82;
  line-height: 1.7;
}

.highlight-card__meta {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.highlight-meta-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-size: 0.88rem;
  font-weight: 600;
  opacity: 0.88;
}

.highlight-meta-item i {
  width: 20px;
  color: rgba(255,255,255,0.9);
}

/* ── Ministères preview ── */
.ministries-preview {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1.5rem;
}

.ministry-preview-card {
  background: white;
  border: 1px solid var(--clr-border);
  border-radius: var(--radius-lg);
  padding: 2rem 1.5rem;
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
  box-shadow: var(--shadow-sm);
  transition: all var(--transition);
}

.ministry-preview-card:hover {
  transform: translateY(-6px);
  box-shadow: var(--shadow-lg);
  border-color: transparent;
}

.ministry-preview-card h4 {
  font-size: 1.05rem;
  font-weight: 800;
  color: var(--clr-navy);
}

.ministry-preview-card p {
  font-size: 0.88rem;
  color: var(--clr-gray-mid);
  line-height: 1.65;
}

/* ── CTA section ── */
.cta-section {
  background: var(--grad-hero);
  margin: 4rem 1.5rem;
  border-radius: var(--radius-xl);
  position: relative;
  overflow: hidden;
  color: white;
}

.cta-section__bg {
  position: absolute;
  inset: 0;
  background:
    radial-gradient(circle at 15% 50%, rgba(232,56,79,0.2) 0%, transparent 50%),
    radial-gradient(circle at 85% 50%, rgba(212,168,67,0.12) 0%, transparent 50%);
}

.cta-section__inner {
  position: relative;
  z-index: 1;
  text-align: center;
  padding: 5rem 2rem;
  max-width: 700px;
  margin: 0 auto;
}

.cta-section__inner h2 {
  font-family: var(--font-heading);
  font-size: clamp(2rem, 4vw, 3rem);
  font-weight: 800;
  margin-bottom: 1rem;
  line-height: 1.2;
}

.cta-section__inner p {
  font-size: 1.1rem;
  opacity: 0.88;
  line-height: 1.8;
  margin-bottom: 2.5rem;
}

.cta-section__actions {
  display: flex;
  gap: 1rem;
  justify-content: center;
  flex-wrap: wrap;
}

/* ── Responsive ── */
@media (max-width: 1100px) {
  .mission-values {
    grid-template-columns: repeat(2, 1fr);
  }

  .meetings-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .stats-band__inner {
    grid-template-columns: repeat(3, 1fr);
  }

  .stats-band__inner .stat-item:nth-child(3) {
    border-right: none;
  }

  .ministries-preview {
    grid-template-columns: repeat(2, 1fr);
  }

  .events-section {
    grid-template-columns: 1fr;
  }

  .highlight-card {
    position: static;
  }
}

@media (max-width: 768px) {
  .mission-block__inner {
    margin-top: -50px;
    padding: 2rem 1.5rem;
    border-radius: var(--radius-lg);
  }

  .mission-values {
    grid-template-columns: 1fr;
  }

  .stats-band {
    margin: 3rem 1rem;
  }

  .stats-band__inner {
    grid-template-columns: repeat(2, 1fr);
    padding: 2rem 1.5rem;
  }

  .stats-band__inner .stat-item {
    border-right: none;
    border-bottom: 1px solid rgba(255,255,255,0.1);
  }

  .meetings-grid {
    grid-template-columns: 1fr;
  }

  .ministries-preview {
    grid-template-columns: 1fr;
  }

  .events-section {
    padding: 3rem 1rem;
    grid-template-columns: 1fr;
  }

  .cta-section {
    margin: 3rem 1rem;
    border-radius: var(--radius-lg);
  }
}

@media (max-width: 480px) {
  .stats-band__inner {
    grid-template-columns: 1fr;
  }

  .cta-section__actions {
    flex-direction: column;
    align-items: center;
  }

  .cta-section__actions .btn {
    width: 100%;
    max-width: 300px;
    justify-content: center;
  }
}
</style>
