<template>
  <div class="contact-form">
    <div class="contact-form__head">
      <div class="icon-box icon-box-lg icon-box-blue">
        <i class="fa-solid fa-paper-plane"></i>
      </div>
      <div>
        <h3>Envoyez-nous un message</h3>
        <p>Nous répondons dans les plus brefs délais</p>
      </div>
    </div>

    <transition name="fade">
      <div v-if="sent" class="contact-form__success">
        <i class="fa-solid fa-circle-check"></i>
        <div>
          <strong>Message envoyé !</strong>
          <p>Merci de nous avoir contactés. Nous reviendrons vers vous très bientôt.</p>
        </div>
      </div>
    </transition>

    <form v-if="!sent" @submit.prevent="submitForm" class="form" novalidate>
      <div class="form-row">
        <div class="form-group">
          <label for="cf-name">Nom complet <span class="required">*</span></label>
          <div class="input-wrap">
            <i class="fa-solid fa-user input-icon"></i>
            <input
              id="cf-name"
              type="text"
              v-model="form.name"
              placeholder="Jean Dupont"
              required
              :class="{ 'has-error': errors.name }"
              @blur="validate('name')"
            />
          </div>
          <span class="error-msg" v-if="errors.name">{{ errors.name }}</span>
        </div>

        <div class="form-group">
          <label for="cf-email">Adresse email <span class="required">*</span></label>
          <div class="input-wrap">
            <i class="fa-solid fa-envelope input-icon"></i>
            <input
              id="cf-email"
              type="email"
              v-model="form.email"
              placeholder="votre@email.com"
              required
              :class="{ 'has-error': errors.email }"
              @blur="validate('email')"
            />
          </div>
          <span class="error-msg" v-if="errors.email">{{ errors.email }}</span>
        </div>
      </div>

      <div class="form-group">
        <label for="cf-phone">Téléphone</label>
        <div class="input-wrap">
          <i class="fa-solid fa-phone input-icon"></i>
          <input id="cf-phone" type="tel" v-model="form.phone" placeholder="+229 XX XX XX XX" />
        </div>
      </div>

      <div class="form-group">
        <label for="cf-subject">Sujet <span class="required">*</span></label>
        <div class="input-wrap input-wrap--select">
          <i class="fa-solid fa-tag input-icon"></i>
          <select id="cf-subject" v-model="form.subject" required :class="{ 'has-error': errors.subject }" @blur="validate('subject')">
            <option value="" disabled>Choisissez un sujet</option>
            <option>Information générale</option>
            <option>Rejoindre l'église</option>
            <option>Ministères & service</option>
            <option>Événements</option>
            <option>Prière & intercession</option>
            <option>Autre</option>
          </select>
        </div>
        <span class="error-msg" v-if="errors.subject">{{ errors.subject }}</span>
      </div>

      <div class="form-group">
        <label for="cf-message">Message <span class="required">*</span></label>
        <div class="input-wrap input-wrap--textarea">
          <i class="fa-solid fa-comment-dots input-icon input-icon--top"></i>
          <textarea
            id="cf-message"
            v-model="form.message"
            rows="5"
            placeholder="Votre message..."
            required
            :class="{ 'has-error': errors.message }"
            @blur="validate('message')"
          ></textarea>
        </div>
        <span class="error-msg" v-if="errors.message">{{ errors.message }}</span>
        <span class="char-count">{{ form.message.length }} / 1000</span>
      </div>

      <button type="submit" class="btn btn-primary submit-btn" :disabled="submitting">
        <span v-if="!submitting">
          <i class="fa-solid fa-paper-plane"></i>
          Envoyer le message
        </span>
        <span v-else>
          <i class="fa-solid fa-spinner fa-spin"></i>
          Envoi en cours…
        </span>
      </button>
    </form>
  </div>
</template>

<script>
export default {
  name: 'ContactForm',
  data() {
    return {
      form: {
        name: '',
        email: '',
        phone: '',
        subject: '',
        message: ''
      },
      errors: {},
      submitting: false,
      sent: false
    }
  },
  methods: {
    validate(field) {
      const e = {}
      if (field === 'name' || field === 'all') {
        if (!this.form.name.trim()) e.name = 'Le nom est requis.'
        else if (this.form.name.trim().length < 2) e.name = 'Au moins 2 caractères.'
      }
      if (field === 'email' || field === 'all') {
        const re = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
        if (!this.form.email.trim()) e.email = "L'email est requis."
        else if (!re.test(this.form.email)) e.email = 'Email invalide.'
      }
      if (field === 'subject' || field === 'all') {
        if (!this.form.subject) e.subject = 'Choisissez un sujet.'
      }
      if (field === 'message' || field === 'all') {
        if (!this.form.message.trim()) e.message = 'Le message est requis.'
        else if (this.form.message.trim().length < 10) e.message = 'Au moins 10 caractères.'
      }
      this.errors = { ...this.errors, ...e }
      if (!e[field]) delete this.errors[field]
      return Object.keys(e).length === 0
    },
    async submitForm() {
      this.errors = {}
      const fields = ['name', 'email', 'subject', 'message']
      let valid = true
      fields.forEach(f => { if (!this.validate(f)) valid = false })
      if (!valid) return

      this.submitting = true
      await new Promise(r => setTimeout(r, 1200))
      this.submitting = false
      this.sent = true
      this.form = { name: '', email: '', phone: '', subject: '', message: '' }
    }
  }
}
</script>

<style scoped>
.contact-form {
  background: white;
  border-radius: var(--radius-xl);
  border: 1px solid var(--clr-border);
  box-shadow: var(--shadow-md);
  padding: 2.5rem;
}

/* ── En-tête ── */
.contact-form__head {
  display: flex;
  align-items: center;
  gap: 1.25rem;
  margin-bottom: 2rem;
  padding-bottom: 1.75rem;
  border-bottom: 1px solid var(--clr-border);
}

.contact-form__head h3 {
  font-size: 1.3rem;
  font-weight: 800;
  color: var(--clr-navy);
}

.contact-form__head p {
  font-size: 0.88rem;
  color: var(--clr-gray-mid);
  margin-top: 2px;
}

/* ── Succès ── */
.contact-form__success {
  display: flex;
  align-items: flex-start;
  gap: 1rem;
  background: #f0fdf4;
  border: 1.5px solid #86efac;
  border-radius: var(--radius-md);
  padding: 1.25rem 1.5rem;
  margin-bottom: 1.5rem;
}

.contact-form__success i {
  font-size: 1.75rem;
  color: #22c55e;
  flex-shrink: 0;
  margin-top: 2px;
}

.contact-form__success strong {
  display: block;
  color: #15803d;
  font-weight: 700;
  font-size: 1rem;
  margin-bottom: 4px;
}

.contact-form__success p {
  color: #166534;
  font-size: 0.9rem;
}

/* ── Formulaire ── */
.form {
  display: flex;
  flex-direction: column;
  gap: 1.4rem;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.4rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
}

label {
  font-size: 0.85rem;
  font-weight: 700;
  color: var(--clr-dark);
}

.required {
  color: var(--clr-red);
  margin-left: 2px;
}

/* Input wrap */
.input-wrap {
  position: relative;
}

.input-icon {
  position: absolute;
  left: 1rem;
  top: 50%;
  transform: translateY(-50%);
  color: var(--clr-gray-soft);
  font-size: 0.9rem;
  pointer-events: none;
  transition: color 0.25s ease;
}

.input-icon--top {
  top: 1rem;
  transform: none;
}

.input-wrap input,
.input-wrap select,
.input-wrap textarea {
  width: 100%;
  padding: 0.85rem 1rem 0.85rem 2.75rem;
  border: 1.5px solid var(--clr-border);
  border-radius: var(--radius-md);
  font-family: var(--font-body);
  font-size: 0.92rem;
  color: var(--clr-dark);
  background: var(--clr-bg);
  transition: all 0.25s ease;
  -webkit-appearance: none;
  appearance: none;
}

.input-wrap textarea {
  padding-top: 0.85rem;
  resize: vertical;
  min-height: 120px;
}

.input-wrap select {
  cursor: pointer;
}

.input-wrap input::placeholder,
.input-wrap textarea::placeholder {
  color: var(--clr-gray-soft);
}

.input-wrap input:focus,
.input-wrap select:focus,
.input-wrap textarea:focus {
  outline: none;
  border-color: var(--clr-blue);
  background: white;
  box-shadow: 0 0 0 3px rgba(26, 79, 160, 0.1);
}

.input-wrap:focus-within .input-icon {
  color: var(--clr-blue);
}

.has-error {
  border-color: var(--clr-red) !important;
  background: var(--clr-red-light) !important;
}

.error-msg {
  font-size: 0.78rem;
  color: var(--clr-red);
  font-weight: 600;
}

.char-count {
  font-size: 0.75rem;
  color: var(--clr-gray-soft);
  text-align: right;
  margin-top: -0.1rem;
}

/* ── Bouton ── */
.submit-btn {
  width: 100%;
  justify-content: center;
  font-size: 1rem;
  padding: 1rem;
  margin-top: 0.5rem;
}

.submit-btn:disabled {
  opacity: 0.75;
  cursor: not-allowed;
  transform: none !important;
}

/* ── Transitions ── */
.fade-enter-active, .fade-leave-active { transition: opacity 0.4s ease; }
.fade-enter-from, .fade-leave-to { opacity: 0; }

/* ── Responsive ── */
@media (max-width: 600px) {
  .contact-form { padding: 1.75rem 1.25rem; }
  .form-row { grid-template-columns: 1fr; }
}
</style>
