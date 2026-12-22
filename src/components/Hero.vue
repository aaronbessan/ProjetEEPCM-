<template>
  <section class="hero" aria-label="Accueil EEPCM">

    <div class="hero__inner">

      <!-- Colonne gauche : texte épuré -->
      <div class="hero__content">

        <div class="hero__label">
          <span class="label-dot"></span>
          EEPCM · Fondée sur la Parole
        </div>

        <h1 class="hero__title">
          Bienvenue dans la<br>
          <em>Maison de Dieu</em>
        </h1>

        <p class="hero__subtitle">
          Une communauté vivante, fondée sur la foi et ouverte à tous.
          La Parole du Christ au Monde.
        </p>

        <div class="hero__actions">
          <router-link to="/contact" class="btn btn-primary">
            Nous rejoindre <i class="fa-solid fa-arrow-right"></i>
          </router-link>
          <router-link to="/services" class="btn btn-secondary">
            Découvrir <i class="fa-solid fa-chevron-down"></i>
          </router-link>
        </div>

      </div>

      <!-- Colonne droite : photo communauté + stats -->
      <div class="hero__visual">
        <div class="hero__photo-frame">
          <!-- Placeholder photo — remplacer src par une vraie photo de culte -->
          <div class="hero__photo-placeholder">
            <i class="fa-solid fa-people-group"></i>
            <span>Photo de la communauté</span>
          </div>
        </div>

        <!-- Stats en ligne sous la photo -->
        <div class="hero__stats">
          <div class="hero__stat" v-for="stat in stats" :key="stat.label">
            <strong>{{ stat.value }}</strong>
            <span>{{ stat.label }}</span>
          </div>
        </div>
      </div>

    </div>

    <!-- Citation déplacée hors du bloc principal -->
    <div class="hero__verse-band">
      <div class="hero__verse">
        <span class="verse-mark">«</span>
        <blockquote>
          Car Dieu a tant aimé le monde qu'il a donné son Fils unique,
          afin que quiconque croit en lui ne périsse point,
          mais qu'il ait la vie éternelle.
        </blockquote>
        <cite>Jean 3:16</cite>
      </div>
    </div>

  </section>
</template>

<script>
export default {
  name: 'Hero',
  data() {
    return {
      stats: [
        { value: '20+',    label: 'Ans de mission' },
        { value: '1 000+', label: 'Fidèles actifs' },
        { value: '50+',    label: 'Pays touchés' }
      ]
    }
  }
}
</script>

<style scoped>
/* ────────────────────────────────────
   Palette locale (fond clair)
──────────────────────────────────── */
.hero {
  --rouge: #c62828;
  --bleu:  #1e5fbf;
  --texte: #1f2937;
  --bg:    #fffaf8;
  --border:#f0dedb;

  background: var(--bg);
  color: var(--texte);
  padding: 7rem 1.5rem 0;
  position: relative;
  overflow: hidden;
}

/* Légère texture géométrique en arrière-plan */
.hero::before {
  content: '';
  position: absolute;
  inset: 0;
  background-image:
    radial-gradient(circle at 90% 10%, rgba(198,40,40,0.06) 0%, transparent 50%),
    radial-gradient(circle at 5% 80%,  rgba(30,95,191,0.05) 0%, transparent 50%);
  pointer-events: none;
}

/* ── Layout deux colonnes ── */
.hero__inner {
  position: relative;
  z-index: 1;
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
  padding-bottom: 4rem;
}

/* ── Colonne texte ── */
.hero__content {
  display: flex;
  flex-direction: column;
  gap: 1.75rem;
}

/* Badge */
.hero__label {
  display: inline-flex;
  align-items: center;
  gap: 0.6rem;
  background: white;
  border: 1px solid var(--border);
  border-radius: var(--radius-pill);
  padding: 0.45rem 1.1rem;
  font-size: 0.78rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--rouge);
  width: fit-content;
  box-shadow: var(--shadow-xs);
  animation: fadeInUp 0.7s ease backwards;
}

.label-dot {
  width: 7px;
  height: 7px;
  background: var(--rouge);
  border-radius: 50%;
}

/* Titre */
.hero__title {
  font-family: var(--font-heading);
  font-size: clamp(2.6rem, 5vw, 4.2rem);
  font-weight: 800;
  line-height: 1.1;
  letter-spacing: -0.025em;
  color: var(--bleu);
  margin: 0;
  animation: fadeInUp 0.7s ease 0.1s backwards;
}

.hero__title em {
  font-style: italic;
  color: var(--rouge);
  /* Pas de soulignement */
  text-decoration: none;
}

/* Sous-titre */
.hero__subtitle {
  font-size: 1.1rem;
  color: #4b5563;
  line-height: 1.8;
  max-width: 480px;
  margin: 0;
  animation: fadeInUp 0.7s ease 0.2s backwards;
}

/* Boutons */
.hero__actions {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
  animation: fadeInUp 0.7s ease 0.3s backwards;
}

/* Bouton primaire : rouge plein, texte blanc */
.hero__actions .btn-primary {
  background: var(--rouge);
  color: white;
  box-shadow: 0 4px 18px rgba(198,40,40,0.35);
}

.hero__actions .btn-primary:hover {
  background: #b71c1c;
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(198,40,40,0.4);
}

/* Bouton secondaire : contour bleu, texte bleu */
.hero__actions .btn-secondary {
  background: transparent;
  color: var(--bleu);
  border: 1.5px solid var(--bleu);
}

.hero__actions .btn-secondary:hover {
  background: var(--bleu);
  color: white;
  transform: translateY(-2px);
}

/* ── Colonne visuelle ── */
.hero__visual {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  animation: fadeIn 0.9s ease 0.3s backwards;
}

/* Cadre photo */
.hero__photo-frame {
  border-radius: var(--radius-xl);
  overflow: hidden;
  box-shadow: var(--shadow-xl);
  aspect-ratio: 4 / 3;
  background: #e8e0dc;
  position: relative;
}

/* Placeholder jusqu'à ce qu'une vraie photo soit disponible */
.hero__photo-placeholder {
  width: 100%;
  height: 100%;
  min-height: 320px;
  background: linear-gradient(135deg, #f5ede8 0%, #e8dbd4 100%);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  color: #c8a89a;
}

.hero__photo-placeholder i {
  font-size: 4rem;
  opacity: 0.5;
}

.hero__photo-placeholder span {
  font-size: 0.9rem;
  font-weight: 600;
  opacity: 0.6;
  letter-spacing: 0.05em;
}

/* Stats en ligne */
.hero__stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1px;
  background: var(--border);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  overflow: hidden;
}

.hero__stat {
  background: white;
  padding: 1.1rem 1rem;
  text-align: center;
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
}

.hero__stat strong {
  font-family: var(--font-heading);
  font-size: 1.6rem;
  font-weight: 800;
  color: var(--rouge);
  line-height: 1;
}

.hero__stat span {
  font-size: 0.75rem;
  font-weight: 600;
  color: #6b7280;
  letter-spacing: 0.03em;
}

/* ── Citation — bande pleine largeur sous le hero ── */
.hero__verse-band {
  background: white;
  border-top: 1px solid var(--border);
  padding: 2.5rem 1.5rem;
  position: relative;
  z-index: 1;
}

.hero__verse {
  max-width: 800px;
  margin: 0 auto;
  display: flex;
  align-items: flex-start;
  gap: 1.5rem;
}

.verse-mark {
  font-family: var(--font-heading);
  font-size: 5rem;
  line-height: 0.8;
  color: var(--rouge);
  opacity: 0.25;
  flex-shrink: 0;
  margin-top: 0.3rem;
  /* Pas de fond, pas de box-shadow */
  background: none;
  box-shadow: none;
}

.hero__verse blockquote {
  font-family: var(--font-heading);
  font-size: 1.15rem;
  font-style: italic;
  color: #374151;
  line-height: 1.75;
  flex: 1;
}

.hero__verse cite {
  display: block;
  margin-top: 0.6rem;
  font-size: 0.82rem;
  font-weight: 700;
  color: var(--rouge);
  font-style: normal;
  letter-spacing: 0.06em;
  text-transform: uppercase;
}

/* ── Responsive ── */
@media (max-width: 900px) {
  .hero__inner {
    grid-template-columns: 1fr;
    gap: 2.5rem;
    padding-bottom: 3rem;
  }

  .hero__visual {
    order: -1;
  }

  .hero__photo-placeholder {
    min-height: 240px;
  }

  .hero__verse {
    flex-direction: column;
    gap: 0.5rem;
  }

  .verse-mark {
    font-size: 3rem;
  }
}

@media (max-width: 540px) {
  .hero {
    padding: 5.5rem 1rem 0;
  }

  .hero__title {
    font-size: 2.2rem;
  }

  .hero__actions {
    flex-direction: column;
  }

  .hero__actions .btn {
    width: 100%;
    justify-content: center;
  }

  .hero__stats {
    grid-template-columns: repeat(3, 1fr);
  }

  .hero__stat strong {
    font-size: 1.3rem;
  }
}
</style>
