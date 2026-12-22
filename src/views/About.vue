<template>
  <div class="about-page">

    <!-- Hero -->
    <div class="page-hero">
      <div class="page-hero-inner">
        <div class="page-hero-label">
          <i class="fa-solid fa-circle-info"></i> À Propos de Nous
        </div>
        <h1>Notre <em>Histoire</em> &amp; nos Valeurs</h1>
        <p>
          Découvrez qui nous sommes, ce en quoi nous croyons 
          et la vision qui guide chacun de nos pas.
        </p>
      </div>
    </div>

    <!-- Mission + Vision -->
    <section class="section">
      <div class="about-two-col">
        <div class="about-text-col">
          <div class="section-label">Mission</div>
          <h2 class="section-title">Proclamer la Parole. Transformer les Vies.</h2>
          <p>
            L'Église d'Évangélisation La Parole du Christ au Monde (EEPCM) est une communauté 
            de croyants passionnés par la proclamation de l'Évangile à toute la création. 
            Fondée sur la Parole de Dieu et guidée par le Saint-Esprit, notre mission est 
            de porter la Bonne Nouvelle à toutes les nations, sans frontières ni limites.
          </p>
          <p>
            Nous croyons que chaque vie peut être transformée par la puissance de Jésus-Christ, 
            et que l'Église est appelée à être sel et lumière dans le monde. C'est pourquoi 
            nous nous engageons à former des disciples authentiques, à soutenir les familles 
            et à servir nos communautés avec amour et intégrité.
          </p>
          <router-link to="/contact" class="btn btn-primary">
            Nous rejoindre <i class="fa-solid fa-arrow-right"></i>
          </router-link>
        </div>
        <div class="about-visual-col">
          <div class="about-visual-card">
            <div class="visual-emblem">
              <svg viewBox="0 0 120 120" fill="none" xmlns="http://www.w3.org/2000/svg">
                <circle cx="60" cy="60" r="58" stroke="white" stroke-width="2" opacity="0.6"/>
                <ellipse cx="60" cy="60" rx="24" ry="58" stroke="white" stroke-width="1.5" opacity="0.45"/>
                <line x1="2" y1="60" x2="118" y2="60" stroke="white" stroke-width="2" opacity="0.4"/>
                <line x1="10" y1="38" x2="110" y2="38" stroke="white" stroke-width="1" opacity="0.3"/>
                <line x1="10" y1="82" x2="110" y2="82" stroke="white" stroke-width="1" opacity="0.3"/>
                <rect x="53" y="30" width="14" height="40" rx="2" fill="white" opacity="0.95"/>
                <rect x="40" y="47" width="40" height="12" rx="2" fill="white" opacity="0.95"/>
              </svg>
            </div>
            <div class="about-visual-quote">
              <i class="fa-solid fa-quote-left"></i>
              <p>"Car il a tant aimé le monde qu'il a donné son Fils unique."</p>
              <span>Jean 3:16</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Vision -->
    <section class="vision-band">
      <div class="vision-band__inner">
        <div class="section-label" style="color:rgba(255,255,255,0.9)">Notre Vision</div>
        <h2 class="section-title" style="color:white">Une Église Sans Frontières</h2>
        <p style="color:rgba(255,255,255,0.78);max-width:700px;margin:0 auto 3rem;text-align:center;line-height:1.8;font-size:1.05rem">
          Nous aspirons à être une église mondiale qui transforme des vies, 
          équipe des leaders et établit des communautés chrétiennes vivantes 
          dans chaque nation, pour la gloire de Dieu.
        </p>
        <div class="vision-pillars">
          <div class="vision-pillar" v-for="pillar in visionPillars" :key="pillar.title">
            <div class="vision-pillar__number">{{ pillar.number }}</div>
            <h4>{{ pillar.title }}</h4>
            <p>{{ pillar.text }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Valeurs fondamentales -->
    <section class="section">
      <div class="section-header centered">
        <div class="section-label">Nos Fondements</div>
        <h2 class="section-title centered">Valeurs Fondamentales</h2>
        <p class="section-subtitle centered">Ce qui guide chacune de nos décisions et actions au quotidien.</p>
      </div>

      <div class="values-grid">
        <div class="value-card" v-for="val in coreValues" :key="val.title">
          <div class="icon-box icon-box-lg" :class="val.iconClass">
            <i :class="val.icon"></i>
          </div>
          <div class="value-card__body">
            <h4>{{ val.title }}</h4>
            <p>{{ val.text }}</p>
          </div>
          <div class="value-card__accent"></div>
        </div>
      </div>
    </section>

    <!-- Timeline / Histoire -->
    <section class="timeline-section">
      <div class="section-header centered" style="max-width:1240px;margin:0 auto 3rem;padding:0 1.5rem">
        <div class="section-label">Notre Parcours</div>
        <h2 class="section-title centered">Les Grandes Étapes</h2>
        <p class="section-subtitle centered">Une histoire de foi, de persévérance et de grâce.</p>
      </div>
      <div class="timeline">
        <div class="timeline-item" v-for="(item, i) in timeline" :key="i" :class="i % 2 === 0 ? 'timeline-item--left' : 'timeline-item--right'">
          <div class="timeline-item__content">
            <span class="timeline-year">{{ item.year }}</span>
            <h4>{{ item.title }}</h4>
            <p>{{ item.text }}</p>
          </div>
          <div class="timeline-dot"></div>
        </div>
      </div>
    </section>

    <!-- CTA -->
    <section class="section" style="padding-bottom:5rem">
      <div class="about-cta-box">
        <div>
          <h3>Prêt à faire partie de l'aventure ?</h3>
          <p>Rejoignez des milliers de croyants qui vivent leur foi pleinement au sein de la famille EEPCM.</p>
        </div>
        <div class="about-cta-box__actions">
          <router-link to="/contact" class="btn btn-primary">
            <i class="fa-solid fa-envelope"></i> Contactez-nous
          </router-link>
          <router-link to="/ministries" class="btn btn-outline">
            <i class="fa-solid fa-hands-holding-circle"></i> Nos Ministères
          </router-link>
        </div>
      </div>
    </section>

  </div>
</template>

<script>
export default {
  name: 'About',
  data() {
    return {
      visionPillars: [
        { number: '01', title: 'Évangélisation', text: "Porter l'Évangile à toute créature, dans toutes les nations et toutes les langues." },
        { number: '02', title: 'Formation',      text: "Former des disciples solides, équipés pour servir et exercer leur appel avec excellence." },
        { number: '03', title: 'Transformation', text: "Voir des vies, des familles et des communautés transformées par la puissance de Dieu." },
        { number: '04', title: 'Implantation',   text: "Établir des communautés chrétiennes vivantes dans chaque ville, chaque pays." }
      ],
      coreValues: [
        { icon: 'fa-solid fa-bible',              iconClass: 'icon-box-blue', title: 'La Parole de Dieu',    text: "La Bible est l'autorité suprême de notre foi et de notre pratique. Nous en enseignons l'intégralité avec fidélité." },
        { icon: 'fa-solid fa-dove',               iconClass: 'icon-box-red',  title: 'Le Saint-Esprit',      text: "Nous croyons aux dons et à la puissance du Saint-Esprit, actifs et nécessaires dans la vie du croyant." },
        { icon: 'fa-solid fa-earth-africa',       iconClass: 'icon-box-blue', title: "L'Évangélisation",    text: "Partager l'amour de Christ avec tous les peuples est au cœur de notre ADN d'église." },
        { icon: 'fa-solid fa-hands-helping',      iconClass: 'icon-box-red',  title: 'La Communion',         text: "Nous sommes une famille unie dans l'amour fraternel, qui se soutient mutuellement." },
        { icon: 'fa-solid fa-hands-praying',      iconClass: 'icon-box-blue', title: 'La Prière',            text: "La prière est le pilier de notre vie spirituelle. Nous intercédons pour l'Église et les nations." },
        { icon: 'fa-solid fa-graduation-cap',     iconClass: 'icon-box-red',  title: 'La Formation',         text: "Nous investissons dans la formation des leaders et des disciples pour multiplier l'impact du Royaume." }
      ],
      timeline: [
        { year: '2000+', title: 'Fondation de l\'EEPCM',          text: "L'Église est fondée avec la vision de porter la Parole du Christ à travers le monde, en commençant par l'Afrique." },
        { year: '2005',  title: 'Premières implantations',         text: "Les premières communautés EEPCM s'établissent dans plusieurs villes et pays africains." },
        { year: '2010',  title: 'Expansion internationale',        text: "L'EEPCM franchit les frontières du continent et implante des communautés en Europe et en Amérique." },
        { year: '2015',  title: 'Centre de formation',             text: "Ouverture du centre de formation pour équiper les leaders et disciples selon la Parole de Dieu." },
        { year: '2020',  title: 'Plus de 50 pays touchés',         text: "La vision mondiale se concrétise : l'EEPCM est présente sur tous les continents." },
        { year: "Aujourd'hui", title: 'Une famille mondiale',       text: "Plus de 1 000 membres actifs, 15+ églises partenaires et une vision intacte : toutes les nations pour Christ." }
      ]
    }
  }
}
</script>

<style scoped>
/* ── Two-col ── */
.about-two-col {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
}

.about-text-col {
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
}

.about-text-col p {
  color: var(--clr-gray-mid);
  line-height: 1.85;
  font-size: 0.98rem;
}

/* Carte visuelle bleue */
.about-visual-card {
  background: var(--grad-hero);
  border-radius: var(--radius-xl);
  padding: 3rem 2.5rem;
  color: white;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2rem;
  min-height: 420px;
  justify-content: center;
  box-shadow: var(--shadow-xl);
  position: relative;
  overflow: hidden;
}

.about-visual-card::before {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at 80% 20%, rgba(232,56,79,0.2) 0%, transparent 50%);
}

.visual-emblem {
  position: relative;
  z-index: 1;
}

.visual-emblem svg {
  width: 160px;
  height: 160px;
  animation: float 10s ease-in-out infinite;
}

.about-visual-quote {
  position: relative;
  z-index: 1;
  text-align: center;
}

.about-visual-quote i {
  font-size: 1.75rem;
  color: rgba(255,255,255,0.9);
  margin-bottom: 0.75rem;
  display: block;
}

.about-visual-quote p {
  font-style: italic;
  font-size: 1rem;
  line-height: 1.7;
  opacity: 0.9;
  margin-bottom: 0.5rem;
}

.about-visual-quote span {
  font-size: 0.85rem;
  font-weight: 700;
  opacity: 0.65;
}

/* ── Vision band ── */
.vision-band {
  background: var(--grad-hero);
  margin: 4rem 1.5rem;
  border-radius: var(--radius-xl);
  padding: 4rem 2.5rem;
  position: relative;
  overflow: hidden;
}

.vision-band::before {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at 10% 50%, rgba(232,56,79,0.15) 0%, transparent 50%),
              radial-gradient(circle at 90% 50%, rgba(212,168,67,0.1) 0%, transparent 50%);
}

.vision-band__inner {
  position: relative;
  z-index: 1;
  text-align: center;
  max-width: 1240px;
  margin: 0 auto;
}

.vision-pillars {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1.5rem;
  margin-top: 1rem;
}

.vision-pillar {
  background: rgba(255,255,255,0.08);
  border: 1px solid rgba(255,255,255,0.12);
  backdrop-filter: blur(10px);
  border-radius: var(--radius-lg);
  padding: 2rem 1.5rem;
  text-align: center;
  transition: all 0.35s ease;
}

.vision-pillar:hover {
  background: rgba(255,255,255,0.14);
  transform: translateY(-6px);
}

.vision-pillar__number {
  font-family: var(--font-heading);
  font-size: 3rem;
  font-weight: 800;
  color: rgba(255,255,255,0.9);
  opacity: 0.6;
  line-height: 1;
  margin-bottom: 0.5rem;
}

.vision-pillar h4 {
  font-size: 1.1rem;
  font-weight: 800;
  color: white;
  margin-bottom: 0.6rem;
}

.vision-pillar p {
  font-size: 0.88rem;
  color: rgba(255,255,255,0.7);
  line-height: 1.65;
}

/* ── Valeurs ── */
.values-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.5rem;
}

.value-card {
  background: white;
  border: 1px solid var(--clr-border);
  border-radius: var(--radius-lg);
  padding: 2rem;
  display: flex;
  align-items: flex-start;
  gap: 1.25rem;
  box-shadow: var(--shadow-sm);
  transition: all var(--transition);
  position: relative;
  overflow: hidden;
}

.value-card:hover {
  transform: translateY(-6px);
  box-shadow: var(--shadow-lg);
  border-color: transparent;
}

.value-card__body h4 {
  font-size: 1rem;
  font-weight: 800;
  color: var(--clr-navy);
  margin-bottom: 0.4rem;
}

.value-card__body p {
  font-size: 0.87rem;
  color: var(--clr-gray-mid);
  line-height: 1.65;
}

.value-card__accent {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 3px;
  background: var(--grad-blue);
  opacity: 0;
  transition: opacity var(--transition);
}

.value-card:hover .value-card__accent {
  opacity: 1;
}

/* ── Timeline ── */
.timeline-section {
  background: var(--clr-bg);
  padding: 5rem 1.5rem;
}

.timeline {
  position: relative;
  max-width: 900px;
  margin: 0 auto;
  padding: 0 1.5rem;
}

.timeline::before {
  content: '';
  position: absolute;
  left: 50%;
  top: 0;
  bottom: 0;
  width: 2px;
  background: var(--clr-border);
  transform: translateX(-50%);
}

.timeline-item {
  display: flex;
  justify-content: flex-end;
  padding-right: calc(50% + 2.5rem);
  margin-bottom: 2.5rem;
  position: relative;
}

.timeline-item--right {
  justify-content: flex-start;
  padding-right: 0;
  padding-left: calc(50% + 2.5rem);
}

.timeline-item__content {
  background: white;
  border: 1px solid var(--clr-border);
  border-radius: var(--radius-lg);
  padding: 1.5rem;
  box-shadow: var(--shadow-sm);
  transition: all var(--transition);
  max-width: 340px;
}

.timeline-item__content:hover {
  box-shadow: var(--shadow-md);
  transform: translateY(-3px);
}

.timeline-year {
  display: inline-block;
  font-size: 0.78rem;
  font-weight: 800;
  letter-spacing: 0.08em;
  color: var(--clr-blue);
  background: var(--clr-blue-light);
  padding: 0.3rem 0.85rem;
  border-radius: var(--radius-pill);
  margin-bottom: 0.6rem;
}

.timeline-item__content h4 {
  font-size: 0.98rem;
  font-weight: 800;
  color: var(--clr-navy);
  margin-bottom: 0.4rem;
}

.timeline-item__content p {
  font-size: 0.86rem;
  color: var(--clr-gray-mid);
  line-height: 1.65;
}

.timeline-dot {
  position: absolute;
  left: 50%;
  top: 1.5rem;
  width: 14px;
  height: 14px;
  background: var(--clr-blue);
  border: 3px solid var(--clr-bg);
  border-radius: 50%;
  transform: translateX(-50%);
  box-shadow: 0 0 0 3px rgba(26,79,160,0.2);
}

/* ── CTA box ── */
.about-cta-box {
  background: var(--grad-hero);
  border-radius: var(--radius-xl);
  padding: 2.5rem 3rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 2rem;
  color: white;
  box-shadow: var(--shadow-xl);
}

.about-cta-box h3 {
  font-family: var(--font-heading);
  font-size: 1.5rem;
  font-weight: 800;
  margin-bottom: 0.5rem;
}

.about-cta-box p {
  font-size: 0.95rem;
  opacity: 0.82;
  line-height: 1.65;
}

.about-cta-box__actions {
  display: flex;
  gap: 1rem;
  flex-shrink: 0;
  flex-wrap: wrap;
}

/* ── Responsive ── */
@media (max-width: 1024px) {
  .vision-pillars { grid-template-columns: repeat(2, 1fr); }
  .values-grid    { grid-template-columns: repeat(2, 1fr); }
}

@media (max-width: 768px) {
  .about-two-col  { grid-template-columns: 1fr; gap: 2.5rem; }
  .vision-band    { margin: 3rem 1rem; padding: 3rem 1.5rem; border-radius: var(--radius-lg); }
  .vision-pillars { grid-template-columns: 1fr; }
  .values-grid    { grid-template-columns: 1fr; }

  .timeline::before { left: 20px; }
  .timeline-item     { padding-right: 0; padding-left: 60px; justify-content: flex-start; }
  .timeline-item--right { padding-left: 60px; }
  .timeline-dot      { left: 20px; }
  .timeline-item__content { max-width: 100%; }

  .about-cta-box {
    flex-direction: column;
    text-align: center;
    padding: 2rem;
    border-radius: var(--radius-lg);
  }

  .about-cta-box__actions { justify-content: center; }
}
</style>
