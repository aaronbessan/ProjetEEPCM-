<template>
  <article class="event-card">
    <div class="event-card__date">
      <span class="event-card__day">{{ dayPart }}</span>
      <span class="event-card__month">{{ monthPart }}</span>
    </div>
    <div class="event-card__body">
      <div class="event-card__meta">
        <span class="event-card__badge" v-if="event.categorie">
          <i class="fa-solid fa-tag"></i>
          {{ event.categorie }}
        </span>
        <span class="event-card__location" v-if="event.lieu">
          <i class="fa-solid fa-location-dot"></i>
          {{ event.lieu }}
        </span>
      </div>
      <h3 class="event-card__title">{{ event.titre }}</h3>
      <p class="event-card__desc">{{ event.description }}</p>
      <div class="event-card__footer">
        <span class="event-card__fulldate">
          <i class="fa-regular fa-calendar"></i>
          {{ event.date }}
        </span>
        <router-link v-if="event.lien" :to="event.lien" class="event-card__link">
          Détails <i class="fa-solid fa-arrow-right"></i>
        </router-link>
      </div>
    </div>
  </article>
</template>

<script>
export default {
  name: 'EventCard',
  props: {
    event: {
      type: Object,
      required: true
    }
  },
  computed: {
    dayPart() {
      if (!this.event.date) return ''
      const parts = this.event.date.split(' ')
      return parts[0] || ''
    },
    monthPart() {
      if (!this.event.date) return ''
      const parts = this.event.date.split(' ')
      return parts[1] || ''
    }
  }
}
</script>

<style scoped>
.event-card {
  display: flex;
  gap: 1.25rem;
  background: var(--clr-white);
  border: 1px solid var(--clr-border);
  border-radius: var(--radius-lg);
  padding: 1.5rem;
  box-shadow: var(--shadow-sm);
  transition: all 0.35s var(--ease);
  align-items: flex-start;
}

.event-card:hover {
  transform: translateY(-2px);
  box-shadow: var(--shadow-lg);
  border-color: transparent;
}

/* ── Date box ── */
.event-card__date {
  flex-shrink: 0;
  width: 64px;
  display: flex;
  flex-direction: column;
  align-items: center;
  background: var(--clr-hero);
  border-radius: var(--radius-md);
  padding: 0.75rem 0.5rem;
  color: white;
  line-height: 1;
}

.event-card__day {
  font-family: var(--font-heading);
  font-size: 1.9rem;
  font-weight: 800;
  line-height: 1;
}

.event-card__month {
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  opacity: 0.85;
  margin-top: 4px;
}

/* ── Corps ── */
.event-card__body {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.event-card__meta {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  flex-wrap: wrap;
}

.event-card__badge {
  display: inline-flex;
  align-items: center;
  gap: 0.3rem;
  background: var(--clr-red-light);
  color: var(--clr-red);
  font-size: 0.74rem;
  font-weight: 700;
  padding: 0.25rem 0.75rem;
  border-radius: var(--radius-pill);
}

.event-card__location {
  display: inline-flex;
  align-items: center;
  gap: 0.3rem;
  color: var(--clr-gray-mid);
  font-size: 0.8rem;
  font-weight: 600;
}

.event-card__title {
  font-size: 1.05rem;
  font-weight: 800;
  color: var(--clr-navy);
  line-height: 1.35;
}

.event-card__desc {
  font-size: 0.9rem;
  color: var(--clr-gray-mid);
  line-height: 1.65;
}

.event-card__footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: 0.25rem;
  padding-top: 0.75rem;
  border-top: 1px solid var(--clr-border);
  gap: 1rem;
  flex-wrap: wrap;
}

.event-card__fulldate {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  color: var(--clr-gray-mid);
  font-size: 0.82rem;
  font-weight: 600;
}

.event-card__link {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  color: var(--clr-blue);
  font-size: 0.84rem;
  font-weight: 700;
  transition: gap 0.25s ease;
}

.event-card__link:hover {
  gap: 0.6rem;
}

@media (max-width: 480px) {
  .event-card {
    flex-direction: column;
  }

  .event-card__date {
    width: 100%;
    flex-direction: row;
    gap: 0.5rem;
    padding: 0.6rem 1rem;
    border-radius: var(--radius-md);
  }

  .event-card__day {
    font-size: 1.3rem;
  }
}
</style>



