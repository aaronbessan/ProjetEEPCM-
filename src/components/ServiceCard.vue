<template>
  <div class="service-card">
    <div class="service-icon">
      <i class="fa-solid fa-church"></i>
    </div>
    <div class="service-day">{{ service.jour }}</div>
    <div class="service-time">{{ service.heure }}</div>
    <div class="service-type">{{ service.type }}</div>
  </div>
</template>

<script>
export default {
  name: 'ServiceCard',
  props: {
    service: {
      type: Object,
      required: true
    }
  }
}
</script>

<style scoped>
.service-card {
  background: var(--clr-white);
  border: 1px solid var(--clr-border);
  border-radius: var(--radius-lg);
  padding: 2rem;
  text-align: center;
  box-shadow: var(--shadow-sm);
  transition: border-color var(--transition), box-shadow var(--transition);
}

.service-card:hover {
  border-color: var(--clr-red);
  box-shadow: var(--shadow-md);
}

.service-icon {
  width: 60px;
  height: 60px;
  background: var(--clr-blue-light);
  color: var(--clr-blue);
  border-radius: var(--radius-md);
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 1.5rem;
  font-size: 1.5rem;
}

.service-day {
  font-family: var(--font-heading);
  font-size: 1.6rem;
  font-weight: 700;
  color: var(--clr-navy);
  margin-bottom: 0.4rem;
}

.service-time {
  font-size: 1rem;
  color: var(--clr-gray-mid);
  margin-bottom: 0.5rem;
}

.service-type {
  font-size: 0.95rem;
  color: var(--clr-red);
  font-weight: 700;
}
</style>
