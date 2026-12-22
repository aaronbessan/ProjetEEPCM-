<template>
  <div class="ministries-page">

    <!-- Hero -->
    <div class="page-hero">
      <div class="page-hero-inner">
        <div class="page-hero-label">
          <i class="fa-solid fa-hands-holding-circle"></i> Ministères
        </div>
        <h1>Trouvez votre <em>Appel</em></h1>
        <p>
          Dieu a doté chaque croyant de dons uniques. 
          Découvrez les ministères de l'EEPCM et trouvez votre place pour servir.
        </p>
      </div>
    </div>

    <!-- Introduction -->
    <section class="section">
      <div class="ministries-intro">
        <div class="ministries-intro__text">
          <div class="section-label">Servir ensemble</div>
          <h2 class="section-title">Une Église en Mouvement</h2>
          <p>
            L'Église n'est pas un spectacle où l'on observe — c'est une famille où chacun participe. 
            Chez EEPCM, nous croyons que chaque membre est précieux et porteur d'un appel divin. 
            Nos ministères sont des espaces où vous pouvez grandir, servir et faire la différence.
          </p>
          <p>
            Que vous soyez musicien, intercesseur, évangéliste, enseignant ou simplement désireux de servir, 
            il y a une place pour vous dans la famille EEPCM.
          </p>
          <router-link to="/contact" class="btn btn-primary">
            <i class="fa-solid fa-hand-holding-heart"></i> Je veux servir
          </router-link>
        </div>
        <div class="ministries-intro__stats">
          <div class="intro-stat" v-for="s in introStats" :key="s.label">
            <div class="icon-box icon-box-md" :class="s.iconClass">
              <i :class="s.icon"></i>
            </div>
            <div>
              <div class="intro-stat__value">{{ s.value }}</div>
              <div class="intro-stat__label">{{ s.label }}</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Ministères principaux -->
    <section class="section" style="padding-top:0">
      <div class="section-header centered">
        <div class="section-label">Nos Ministères</div>
        <h2 class="section-title centered">Chaque Don au Service du Roi</h2>
        <p class="section-subtitle centered">Chaque ministère est un maillon essentiel de la vision globale de l'EEPCM.</p>
      </div>

      <div class="ministries-grid">
        <div class="ministry-card" v-for="min in ministries" :key="min.nom">
          <div class="ministry-card__header">
            <div class="icon-box icon-box-lg" :class="min.iconClass">
              <i :class="min.icon"></i>
            </div>
            <span class="badge" :class="min.badgeClass">{{ min.tag }}</span>
          </div>
          <h3>{{ min.nom }}</h3>
          <p>{{ min.description }}</p>
          <ul class="ministry-card__activities">
            <li v-for="act in min.activities" :key="act">
              <i class="fa-solid fa-check"></i> {{ act }}
            </li>
          </ul>
          <router-link to="/contact" class="ministry-card__cta">
            Rejoindre ce ministère <i class="fa-solid fa-arrow-right"></i>
          </router-link>
        </div>
      </div>
    </section>

    <!-- Comment rejoindre -->
    <section class="how-section">
      <div class="how-section__inner">
        <div class="section-header centered" style="margin-bottom:3.5rem">
          <div class="section-label">Process</div>
          <h2 class="section-title centered">Comment Rejoindre un Ministère ?</h2>
          <p class="section-subtitle centered">En 3 étapes simples, trouvez votre place dans la famille EEPCM.</p>
        </div>

        <div class="how-steps">
          <div class="how-step" v-for="(step, i) in steps" :key="i">
            <div class="how-step__number">{{ String(i + 1).padStart(2, '0') }}</div>
            <div class="icon-box icon-box-lg icon-box-blue">
              <i :class="step.icon"></i>
            </div>
            <h4>{{ step.title }}</h4>
            <p>{{ step.text }}</p>
            <div class="how-step__arrow" v-if="i < steps.length - 1" aria-hidden="true">
              <i class="fa-solid fa-arrow-right"></i>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Témoignage / Citation -->
    <section class="section">
      <div class="testimony-box">
        <div class="testimony-box__icon">
          <i class="fa-solid fa-quote-left"></i>
        </div>
        <blockquote>
          "Il y a diversité de dons, mais le même Esprit ; diversité de ministères, mais le même Seigneur ; diversité d'opérations, mais le même Dieu qui opère tout en tous."
        </blockquote>
        <cite>1 Corinthiens 12:4-6</cite>
      </div>
    </section>

    <!-- CTA -->
    <section class="cta-ministries">
      <div class="cta-ministries__inner">
        <div class="icon-box icon-box-xl" style="background:rgba(255,255,255,0.12);border:2px solid rgba(255,255,255,0.2);margin:0 auto 1.5rem">
          <i class="fa-solid fa-people-group" style="color:white;font-size:2.4rem"></i>
        </div>
        <h2>Prêt à Faire la Différence ?</h2>
        <p>Contactez-nous et nous vous aiderons à identifier le ministère qui correspond à vos dons et à votre appel.</p>
        <router-link to="/contact" class="btn btn-primary">
          <i class="fa-solid fa-envelope"></i> Nous contacter
        </router-link>
      </div>
    </section>

  </div>
</template>

<script>
export default {
  name: 'Ministries',
  data() {
    return {
      introStats: [
        { icon: 'fa-solid fa-hands-helping',      iconClass: 'icon-box-blue', value: '8+',   label: 'Ministères actifs' },
        { icon: 'fa-solid fa-users',              iconClass: 'icon-box-red',  value: '500+', label: 'Bénévoles engagés' },
        { icon: 'fa-solid fa-earth-africa',       iconClass: 'icon-box-blue', value: '50+',  label: 'Pays desservis' }
      ],
      ministries: [
        {
          nom: 'Évangélisation & Missions',
          icon: 'fa-solid fa-bullhorn',
          iconClass: 'icon-box-red',
          tag: 'Prioritaire', badgeClass: 'badge-red',
          description: "Au cœur de notre ADN : porter l'Évangile à toutes les nations, dans les rues, les marchés et jusqu'aux extrémités de la terre.",
          activities: ['Évangélisation de rue', 'Croisades en plein air', 'Missions locales & internationales', 'Distribution de matériel biblique']
        },
        {
          nom: 'Musique & Louange',
          icon: 'fa-solid fa-music',
          iconClass: 'icon-box-blue',
          tag: 'Artistes', badgeClass: 'badge-blue',
          description: "Glorifier Dieu par le chant, les instruments et la danse. Un espace pour les musiciens, choristes et artistes qui veulent consacrer leurs talents à Dieu.",
          activities: ['Chorales & groupes de louange', 'Concerts spirituels', 'Formation musicale', 'Louange prophétique']
        },
        {
          nom: 'Ministère Jeunesse',
          icon: 'fa-solid fa-people-group',
          iconClass: 'icon-box-red',
          tag: 'Jeunes', badgeClass: 'badge-red',
          description: "Un espace dynamique pour ancrer les jeunes dans la foi, développer leur leadership et les équiper pour impacter leur génération.",
          activities: ["Rassemblements jeunes", "Camps spirituels", "Formation au leadership", "Sport & activités sociales"]
        },
        {
          nom: 'Prière & Intercession',
          icon: 'fa-solid fa-hands-praying',
          iconClass: 'icon-box-blue',
          tag: 'Intercession', badgeClass: 'badge-blue',
          description: "Pilier de toute l'œuvre : intercéder pour l'Église, les familles, les nations et les dirigeants. La prière déplace des montagnes.",
          activities: ["Cellules de prière", "Nuits de prière", "Intercession pour les nations", "Prière thérapeutique"]
        },
        {
          nom: 'École Biblique',
          icon: 'fa-solid fa-graduation-cap',
          iconClass: 'icon-box-red',
          tag: 'Formation', badgeClass: 'badge-red',
          description: "Former des disciples solides dans la connaissance des Écritures. Des cours bibliques pour tous les niveaux, des débutants aux leaders.",
          activities: ["Cours bibliques hebdomadaires", "Études thématiques", "Préparation au ministère", "Certification biblique"]
        },
        {
          nom: 'Ministère des Femmes',
          icon: 'fa-solid fa-heart',
          iconClass: 'icon-box-blue',
          tag: 'Femmes', badgeClass: 'badge-blue',
          description: "Un espace dédié aux femmes pour grandir spirituellement, trouver leur identité en Christ et s'encourager mutuellement dans la foi.",
          activities: ["Cercles de croissance", "Retraites spirituelles", "Accompagnement familial", "Leadership féminin"]
        },
        {
          nom: 'Ministère des Hommes',
          icon: 'fa-solid fa-shield-halved',
          iconClass: 'icon-box-red',
          tag: 'Hommes', badgeClass: 'badge-red',
          description: "Équiper les hommes pour être des piliers dans leur famille, leur église et leur société, à l'image du Christ.",
          activities: ["Fraternité masculine", "Paternité & famille", "Intégrité & leadership", "Mentorat"]
        },
        {
          nom: 'Action Sociale',
          icon: 'fa-solid fa-hand-holding-heart',
          iconClass: 'icon-box-blue',
          tag: 'Social', badgeClass: 'badge-blue',
          description: "Exprimer l'amour de Dieu à travers des actions concrètes : aide aux pauvres, visites aux malades, soutien aux orphelins et aux veuves.",
          activities: ["Aide alimentaire", "Visites en milieu hospitalier", "Soutien aux orphelins", "Projets communautaires"]
        }
      ],
      steps: [
        {
          icon: 'fa-solid fa-search',
          title: 'Découvrez vos Dons',
          text: 'Réfléchissez à vos passions, vos talents et les besoins de l\'église autour de vous.'
        },
        {
          icon: 'fa-solid fa-envelope',
          title: 'Contactez-nous',
          text: 'Remplissez le formulaire de contact en indiquant le ministère qui vous intéresse.'
        },
        {
          icon: 'fa-solid fa-handshake',
          title: 'Intégrez l\'Équipe',
          text: 'Rencontrez le responsable du ministère et commencez votre aventure de service.'
        }
      ]
    }
  }
}
</script>

<style scoped>
/* ── Introduction ── */
.ministries-intro {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
}

.ministries-intro__text {
  display: flex;
  flex-direction: column;
  gap: 1.1rem;
}

.ministries-intro__text p {
  color: var(--clr-gray-mid);
  line-height: 1.85;
  font-size: 0.98rem;
}

.ministries-intro__stats {
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
}

.intro-stat {
  display: flex;
  align-items: center;
  gap: 1.25rem;
  background: white;
  border: 1px solid var(--clr-border);
  border-radius: var(--radius-lg);
  padding: 1.25rem 1.5rem;
  box-shadow: var(--shadow-sm);
  transition: all var(--transition);
}

.intro-stat:hover {
  transform: translateX(6px);
  box-shadow: var(--shadow-md);
  border-color: var(--clr-blue);
}

.intro-stat__value {
  font-family: var(--font-heading);
  font-size: 1.75rem;
  font-weight: 800;
  color: var(--clr-navy);
  line-height: 1;
}

.intro-stat__label {
  font-size: 0.85rem;
  color: var(--clr-gray-mid);
  font-weight: 600;
}

/* ── Grille ministères ── */
.ministries-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1.5rem;
}

.ministry-card {
  background: white;
  border: 1px solid var(--clr-border);
  border-radius: var(--radius-lg);
  padding: 1.75rem;
  display: flex;
  flex-direction: column;
  gap: 0.85rem;
  box-shadow: var(--shadow-sm);
  transition: all var(--transition);
  position: relative;
  overflow: hidden;
}

.ministry-card::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 3px;
  background: var(--grad-blue);
  opacity: 0;
  transition: opacity var(--transition);
}

.ministry-card:hover {
  transform: translateY(-6px);
  box-shadow: var(--shadow-lg);
  border-color: transparent;
}

.ministry-card:hover::after {
  opacity: 1;
}

.ministry-card__header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 0.75rem;
}

.ministry-card h3 {
  font-size: 1rem;
  font-weight: 800;
  color: var(--clr-navy);
  line-height: 1.3;
}

.ministry-card > p {
  font-size: 0.87rem;
  color: var(--clr-gray-mid);
  line-height: 1.65;
  flex: 1;
}

.ministry-card__activities {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
}

.ministry-card__activities li {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.82rem;
  color: var(--clr-charcoal);
}

.ministry-card__activities i {
  color: var(--clr-blue);
  font-size: 0.8rem;
}

.ministry-card__cta {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  color: var(--clr-blue);
  font-size: 0.85rem;
  font-weight: 700;
  margin-top: 0.25rem;
  transition: gap 0.25s ease;
  padding-top: 0.75rem;
  border-top: 1px solid var(--clr-border);
}

.ministry-card__cta:hover { gap: 0.65rem; }

/* ── Comment rejoindre ── */
.how-section {
  background: var(--clr-bg);
  padding: 5rem 1.5rem;
}

.how-section__inner {
  max-width: 1240px;
  margin: 0 auto;
}

.how-steps {
  display: flex;
  align-items: flex-start;
  gap: 0;
  position: relative;
}

.how-step {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 1rem;
  position: relative;
  padding: 2.5rem 2rem;
  background: white;
  border: 1px solid var(--clr-border);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-sm);
  transition: all var(--transition);
}

.how-step:hover {
  transform: translateY(-6px);
  box-shadow: var(--shadow-lg);
  border-color: transparent;
}

.how-step__number {
  position: absolute;
  top: -16px;
  left: 50%;
  transform: translateX(-50%);
  font-family: var(--font-heading);
  font-size: 0.9rem;
  font-weight: 800;
  background: var(--clr-blue);
  color: white;
  width: 32px;
  height: 32px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: var(--shadow-blue);
}

.how-step h4 {
  font-size: 1rem;
  font-weight: 800;
  color: var(--clr-navy);
}

.how-step p {
  font-size: 0.87rem;
  color: var(--clr-gray-mid);
  line-height: 1.65;
}

.how-step__arrow {
  position: absolute;
  right: -24px;
  top: 50%;
  transform: translateY(-50%);
  color: var(--clr-blue);
  font-size: 1.1rem;
  z-index: 1;
  background: white;
  width: 32px;
  height: 32px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 1px solid var(--clr-border);
  box-shadow: var(--shadow-sm);
}

.how-steps {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2.5rem;
  margin-top: 1rem;
}

/* ── Témoignage ── */
.testimony-box {
  background: var(--grad-hero);
  border-radius: var(--radius-xl);
  padding: 3.5rem;
  text-align: center;
  color: white;
  position: relative;
  overflow: hidden;
}

.testimony-box::before {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at 50% 50%, rgba(212,168,67,0.1) 0%, transparent 60%);
}

.testimony-box__icon {
  font-size: 2.5rem;
  color: rgba(255,255,255,0.9);
  margin-bottom: 1.5rem;
  position: relative;
  z-index: 1;
}

.testimony-box blockquote {
  font-family: var(--font-heading);
  font-size: clamp(1.1rem, 2.5vw, 1.5rem);
  font-style: italic;
  font-weight: 700;
  line-height: 1.6;
  opacity: 0.95;
  max-width: 760px;
  margin: 0 auto 1.25rem;
  position: relative;
  z-index: 1;
}

.testimony-box cite {
  font-size: 0.88rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  opacity: 0.65;
  font-style: normal;
  position: relative;
  z-index: 1;
}

/* ── CTA ── */
.cta-ministries {
  background: var(--grad-hero);
  margin: 0 1.5rem 5rem;
  border-radius: var(--radius-xl);
  position: relative;
  overflow: hidden;
  color: white;
}

.cta-ministries::before {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at 15% 50%, rgba(232,56,79,0.2) 0%, transparent 50%);
}

.cta-ministries__inner {
  position: relative;
  z-index: 1;
  text-align: center;
  padding: 5rem 2rem;
  max-width: 700px;
  margin: 0 auto;
}

.cta-ministries__inner h2 {
  font-family: var(--font-heading);
  font-size: clamp(1.8rem, 3.5vw, 2.8rem);
  font-weight: 800;
  margin-bottom: 1rem;
}

.cta-ministries__inner p {
  font-size: 1.05rem;
  opacity: 0.85;
  line-height: 1.8;
  margin-bottom: 2.5rem;
}

/* ── Responsive ── */
@media (max-width: 1100px) {
  .ministries-grid { grid-template-columns: repeat(2, 1fr); }
}

@media (max-width: 768px) {
  .ministries-intro { grid-template-columns: 1fr; gap: 2.5rem; }
  .ministries-grid  { grid-template-columns: 1fr; }
  .how-steps        { grid-template-columns: 1fr; gap: 2rem; }
  .how-step__arrow  { display: none; }
  .testimony-box    { padding: 2.5rem 1.5rem; border-radius: var(--radius-lg); }
  .cta-ministries   { margin: 0 1rem 3rem; border-radius: var(--radius-lg); }
}
</style>
