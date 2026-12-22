<template>
  <div class="events-page">

    <!-- Hero -->
    <div class="page-hero">
      <div class="page-hero-inner">
        <div class="page-hero-label">
          <i class="fa-solid fa-calendar-days"></i> Agenda
        </div>
        <h1>Nos <em>Événements</em></h1>
        <p>Retrouvez tous nos rassemblements, conférences, séminaires et soirées spirituelles à venir.</p>
      </div>
    </div>

    <!-- Filtres -->
    <section class="filters-bar">
      <div class="filters-bar__inner">
        <div class="filters-bar__label">
          <i class="fa-solid fa-filter"></i> Filtrer par catégorie :
        </div>
        <div class="filter-tags">
          <button
            v-for="cat in categories"
            :key="cat"
            class="filter-tag"
            :class="{ 'filter-tag--active': activeCategory === cat }"
            @click="activeCategory = cat"
          >
            {{ cat }}
          </button>
        </div>
      </div>
    </section>

    <!-- Événement vedette -->
    <section class="section" style="padding-bottom:2rem" v-if="featuredEvent">
      <div class="section-label">Événement Phare</div>
      <div class="featured-event">
        <div class="featured-event__date-col">
          <div class="featured-event__date">
            <span class="featured-event__day">{{ featuredEvent.date.split(' ')[0] }}</span>
            <span class="featured-event__month">{{ featuredEvent.date.split(' ')[1] }}</span>
            <span class="featured-event__year">{{ featuredEvent.date.split(' ')[2] || '' }}</span>
          </div>
          <span class="badge badge-red">
            <i class="fa-solid fa-star"></i> Phare
          </span>
        </div>
        <div class="featured-event__body">
          <div class="featured-event__meta">
            <span class="badge badge-blue">{{ featuredEvent.categorie }}</span>
            <span style="color:var(--clr-gray-mid);font-size:0.85rem">
              <i class="fa-solid fa-location-dot" style="color:var(--clr-red);margin-right:4px"></i>
              {{ featuredEvent.lieu }}
            </span>
          </div>
          <h2>{{ featuredEvent.titre }}</h2>
          <p>{{ featuredEvent.description }}</p>
          <ul class="featured-event__details">
            <li v-for="detail in featuredEvent.details" :key="detail">
              <i class="fa-solid fa-check-circle"></i> {{ detail }}
            </li>
          </ul>
          <router-link to="/contact" class="btn btn-primary">
            <i class="fa-solid fa-bookmark"></i> Je veux participer
          </router-link>
        </div>
      </div>
    </section>

    <!-- Grille des événements -->
    <section class="section" style="padding-top:2rem">
      <div class="section-header">
        <div class="section-label">Calendrier</div>
        <h2 class="section-title">
          {{ activeCategory === 'Tous' ? 'Tous les Événements' : activeCategory }}
        </h2>
        <p class="section-subtitle">{{ filteredEvents.length }} événement(s) à venir</p>
      </div>

      <div v-if="filteredEvents.length" class="events-grid">
        <EventCard v-for="ev in filteredEvents" :key="ev.titre" :event="ev" />
      </div>

      <div v-else class="no-events">
        <i class="fa-solid fa-calendar-xmark"></i>
        <p>Aucun événement dans cette catégorie pour le moment.</p>
        <button class="btn btn-outline" @click="activeCategory = 'Tous'">
          Voir tous les événements
        </button>
      </div>
    </section>

    <!-- Participation CTA -->
    <section class="participate-banner">
      <div class="participate-banner__inner">
        <div class="icon-box icon-box-xl" style="background:rgba(255,255,255,0.12);border:2px solid rgba(255,255,255,0.2)">
          <i class="fa-solid fa-bell" style="color:rgba(255,255,255,0.9);font-size:2.2rem"></i>
        </div>
        <div>
          <h3>Ne manquez aucun événement</h3>
          <p>Inscrivez-vous à notre newsletter ou suivez-nous sur les réseaux sociaux pour rester informé de tous nos événements.</p>
        </div>
        <div class="participate-banner__actions">
          <router-link to="/contact" class="btn btn-primary">
            <i class="fa-solid fa-envelope"></i> S'inscrire
          </router-link>
        </div>
      </div>
    </section>

  </div>
</template>

<script>
import EventCard from '../components/EventCard.vue'

export default {
  name: 'Events',
  components: { EventCard },
  data() {
    return {
      activeCategory: 'Tous',
      categories: ['Tous', 'Convention', 'Formation', 'Louange', 'Évangélisation', 'Prière'],
      evenements: [
        {
          titre: 'Convention Annuelle EEPCM',
          date: '15 Septembre 2026',
          lieu: 'Siège EEPCM – Cotonou',
          description: 'Trois jours de louange intense, d\'enseignement prophétique et de manifestations miraculeuses. Le rendez-vous incontournable de toute la famille EEPCM dans le monde.',
          categorie: 'Convention',
          details: [
            'Louange et adoration continue',
            'Enseignements par des orateurs internationaux',
            'Prière d\'intercession pour les nations',
            'Concerts de louange en soirée',
            'Ateliers de formation pour leaders'
          ],
          featured: true
        },
        {
          titre: 'Séminaire de Formation des Leaders',
          date: '22 Septembre 2026',
          lieu: 'Centre EEPCM',
          description: 'Formation intensive pour responsables de ministères, anciens et évangélistes. Thème : "Équiper les saints pour l\'œuvre du service".',
          categorie: 'Formation'
        },
        {
          titre: 'Soirée de Louange & Adoration',
          date: '30 Septembre 2026',
          lieu: 'Grande Salle – Cotonou',
          description: 'Soirée spéciale réunissant toutes les chorales et musiciens de l\'EEPCM pour un temps de louange exceptionnel.',
          categorie: 'Louange'
        },
        {
          titre: 'Croisade d\'Évangélisation',
          date: '10 Octobre 2026',
          lieu: 'Place publique – Cotonou',
          description: 'Grande croisade en plein air pour porter l\'Évangile au grand public. Témoignages, guérisons et proclamation de la Parole.',
          categorie: 'Évangélisation'
        },
        {
          titre: 'Nuit de Prière & Jeûne',
          date: '18 Octobre 2026',
          lieu: 'Siège EEPCM',
          description: 'Nuit de prière collective pour intercéder pour l\'Église, les familles et les nations. De 20h à l\'aube.',
          categorie: 'Prière'
        },
        {
          titre: 'Conférence Famille & Foi',
          date: '25 Octobre 2026',
          lieu: 'Centre EEPCM',
          description: 'Conférence dédiée aux couples et aux parents pour ancrer leur famille dans les valeurs bibliques.',
          categorie: 'Formation'
        },
        {
          titre: 'Journée de l\'Évangélisation',
          date: '5 Novembre 2026',
          lieu: 'Plusieurs villes',
          description: 'Mobilisation de tous les membres de l\'EEPCM pour des actions d\'évangélisation coordonnées dans plusieurs villes.',
          categorie: 'Évangélisation'
        },
        {
          titre: 'Concert de Noël',
          date: '20 Décembre 2026',
          lieu: 'Siège EEPCM',
          description: 'Magnifique concert de Noël pour célébrer la naissance du Seigneur Jésus avec louange, chants de Noël et témoignages.',
          categorie: 'Louange'
        }
      ]
    }
  },
  computed: {
    featuredEvent() {
      return this.evenements.find(e => e.featured)
    },
    filteredEvents() {
      const list = this.evenements.filter(e => !e.featured)
      if (this.activeCategory === 'Tous') return list
      return list.filter(e => e.categorie === this.activeCategory)
    }
  }
}
</script>

<style scoped>
/* ── Filtres ── */
.filters-bar {
  background: white;
  border-bottom: 1px solid var(--clr-border);
  position: sticky;
  top: 72px;
  z-index: 100;
}

.filters-bar__inner {
  max-width: 1240px;
  margin: 0 auto;
  padding: 1rem 1.5rem;
  display: flex;
  align-items: center;
  gap: 1.25rem;
  flex-wrap: wrap;
}

.filters-bar__label {
  font-size: 0.85rem;
  font-weight: 700;
  color: var(--clr-gray-mid);
  flex-shrink: 0;
  display: flex;
  align-items: center;
  gap: 0.4rem;
}

.filter-tags {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.filter-tag {
  padding: 0.4rem 1.1rem;
  border-radius: var(--radius-pill);
  border: 1.5px solid var(--clr-border);
  background: var(--clr-bg);
  color: var(--clr-charcoal);
  font-size: 0.84rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.25s ease;
  font-family: var(--font-body);
}

.filter-tag:hover {
  border-color: var(--clr-blue);
  color: var(--clr-blue);
  background: var(--clr-blue-light);
}

.filter-tag--active {
  background: var(--clr-blue);
  color: white;
  border-color: var(--clr-blue);
}

/* ── Événement vedette ── */
.featured-event {
  background: white;
  border: 1px solid var(--clr-border);
  border-radius: var(--radius-xl);
  padding: 2.5rem;
  display: grid;
  grid-template-columns: 160px 1fr;
  gap: 2.5rem;
  align-items: start;
  box-shadow: var(--shadow-md);
}

.featured-event__date-col {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
}

.featured-event__date {
  background: var(--clr-hero);
  border-radius: var(--radius-lg);
  padding: 1.5rem 1rem;
  color: white;
  text-align: center;
  width: 100%;
}

.featured-event__day {
  display: block;
  font-family: var(--font-heading);
  font-size: 3rem;
  font-weight: 800;
  line-height: 1;
}

.featured-event__month {
  display: block;
  font-size: 0.85rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  opacity: 0.82;
  margin-top: 4px;
}

.featured-event__year {
  display: block;
  font-size: 0.78rem;
  opacity: 0.6;
  margin-top: 2px;
}

.featured-event__body {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.featured-event__meta {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  flex-wrap: wrap;
}

.featured-event__body h2 {
  font-family: var(--font-heading);
  font-size: 1.9rem;
  font-weight: 800;
  color: var(--clr-navy);
  line-height: 1.25;
}

.featured-event__body > p {
  color: var(--clr-gray-mid);
  line-height: 1.8;
  font-size: 0.98rem;
}

.featured-event__details {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
}

.featured-event__details li {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  font-size: 0.88rem;
  color: var(--clr-charcoal);
}

.featured-event__details i {
  color: var(--clr-blue);
  font-size: 0.85rem;
}

/* ── Grille ── */
.events-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1.25rem;
}

/* ── Vide ── */
.no-events {
  text-align: center;
  padding: 4rem 2rem;
  color: var(--clr-gray-mid);
}

.no-events i {
  font-size: 3rem;
  color: var(--clr-border);
  display: block;
  margin-bottom: 1rem;
}

.no-events p {
  margin-bottom: 1.5rem;
  font-size: 1rem;
}

/* ── CTA bannière ── */
.participate-banner {
  background: var(--clr-hero);
  margin: 0 1.5rem 5rem;
  border-radius: var(--radius-xl);
  padding: 2.5rem 3rem;
  color: white;
  box-shadow: var(--shadow-xl);
}

.participate-banner__inner {
  max-width: 1240px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  gap: 2rem;
}

.participate-banner__inner h3 {
  font-family: var(--font-heading);
  font-size: 1.4rem;
  font-weight: 800;
  margin-bottom: 0.4rem;
}

.participate-banner__inner p {
  font-size: 0.9rem;
  opacity: 0.78;
  line-height: 1.65;
}

.participate-banner__inner > div:nth-child(2) {
  flex: 1;
}

.participate-banner__actions {
  flex-shrink: 0;
}

/* ── Responsive ── */
@media (max-width: 768px) {
  .featured-event {
    grid-template-columns: 1fr;
  }

  .featured-event__date-col {
    flex-direction: row;
    justify-content: flex-start;
    align-items: center;
  }

  .featured-event__date {
    width: auto;
    padding: 1rem;
    display: flex;
    align-items: center;
    gap: 0.75rem;
  }

  .featured-event__day { font-size: 2rem; }

  .events-grid {
    grid-template-columns: 1fr;
  }

  .participate-banner {
    margin: 0 1rem 3rem;
    padding: 2rem 1.5rem;
    border-radius: var(--radius-lg);
  }

  .participate-banner__inner {
    flex-direction: column;
    text-align: center;
  }

  .filters-bar {
    top: 72px;
  }
}
</style>


