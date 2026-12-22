<template>
  <div class="service-card">
    <div class="service-icon">
      <i class="fas fa-church"></i>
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
  background: white;
  border-radius: 20px;
  padding: 2.5rem;
  box-shadow: 0 10px 40px rgba(0,0,0,0.08);
  transition: all 0.4s ease;
  border: 2px solid transparent;
  text-align: center;
}

.service-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 15px 50px rgba(230, 57, 70, 0.15);
  border-color: var(--primary-red);
}

.service-icon {
  width: 70px;
  height: 70px;
  background: linear-gradient(135deg, var(--primary-red), var(--accent-blue));
  border-radius: 15px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 1.5rem;
  font-size: 2rem;
}

.service-day {
  font-size: 1.8rem;
  font-weight: 700;
  color: var(--primary-blue);
  margin-bottom: 0.5rem;
}

.service-time {
  font-size: 1.2rem;
  color: var(--gray);
  margin-bottom: 0.5rem;
}

.service-type {
  font-size: 1.1rem;
  color: var(--primary-red);
  font-weight: 600;
}
</style>