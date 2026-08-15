<template>
  <section id="home" class="section" aria-labelledby="home-title">
    <div id="homeCarousel" class="carousel slide" data-bs-ride="carousel">
      <div class="carousel-indicators">
        <button type="button" data-bs-target="#homeCarousel" data-bs-slide-to="0" class="active"
          aria-current="true"></button>
        <button type="button" data-bs-target="#homeCarousel" data-bs-slide-to="1"></button>
        <button type="button" data-bs-target="#homeCarousel" data-bs-slide-to="2"></button>
      </div>

      <div class="carousel-inner">
        <div class="carousel-item active" :style="{ backgroundImage: `url(${slideBackgrounds.one})` }">
          <div class="carousel-content">
            <h1 id="home-title">Welcome to Wuthering Waves</h1>
            <p>Discover a fan-friendly guide to Wuthering Waves characters, regions, and lore.</p>
          </div>
        </div>
        <div class="carousel-item" :style="{ backgroundImage: `url(${slideBackgrounds.two})` }">
          <div class="carousel-content">
            <h2>Meet the Characters</h2>
            <a href="#characters" class="btn btn-primary mt-5">Take me there</a>
          </div>
        </div>
        <div class="carousel-item" :style="{ backgroundImage: `url(${slideBackgrounds.three})` }">
          <div class="carousel-content">
            <h2>Explore Regions</h2>
            <a href="#regions" class="btn btn-primary mt-5">Take me there</a>
          </div>
        </div>
      </div>

      <button class="carousel-control-prev" type="button" data-bs-target="#homeCarousel" data-bs-slide="prev">
        <span class="carousel-control-prev-icon" aria-hidden="true"></span>
        <span class="visually-hidden">Previous</span>
      </button>
      <button class="carousel-control-next" type="button" data-bs-target="#homeCarousel" data-bs-slide="next">
        <span class="carousel-control-next-icon" aria-hidden="true"></span>
        <span class="visually-hidden">Next</span>
      </button>
    </div>

    <div class="hero-intro">
      <!-- <h2>Explore Wuthering Waves</h2> -->
      <!-- <p>Browse a curated collection of Resonators, iconic regions, and key lore details for the hit action RPG.</p> -->
    </div>
  </section>
</template>

<script>
import wuwabg1 from '../assets/wuwabg1.webp'
import wuwabg2 from '../assets/wuwabg2.webp'
import wuwabg3 from '../assets/wuwabg3.webp'

export default {
  data() {
    return {
      slideBackgrounds: {
        one: wuwabg1,
        two: wuwabg2,
        three: wuwabg3
      }
    }
  }
}
</script>

<style scoped>
.section {
  padding: 0;
}

.carousel-inner {
  font-family: 'Poppins', sans-serif;
  min-height: 320px;
  overflow: hidden;
  background-color: rgb(53, 53, 54);
  border-radius: 0 0 20px 20px;
}

.carousel-item {
  min-height: 320px;
  background-color: rgb(53, 53, 54);
  color: white;
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}

.carousel-content {
  min-height: 320px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: 2rem;
  position: relative;
  isolation: isolate;
}

.carousel-content::before {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, rgba(0, 0, 0, 0.45), rgba(0, 0, 0, 0.2));
  z-index: -1;
}

.carousel-item h1,
.carousel-item h2 {
  text-align: center;
  margin: 0;
  text-shadow: 0 2px 8px rgba(0, 0, 0, 0.8);
}

.carousel-item p {
  text-align: center;
  margin-top: 0.75rem;
  max-width: 600px;
  text-shadow: 0 2px 8px rgba(0, 0, 0, 0.8);
}

.hero-intro {
  padding: 2rem 1.5rem 2.5rem;
  text-align: center;
  font-family: 'Poppins', sans-serif;
  color: #243447;
}

.hero-intro h2 {
  font-family: 'Cinzel', serif;
  font-size: 1.8rem;
  margin-bottom: 0.5rem;
}

.hero-intro p {
  max-width: 700px;
  margin: 0 auto;
  line-height: 1.7;
}

@media (max-width: 768px) {
  .carousel-item,
  .carousel-content {
    min-height: 220px;
  }

  .hero-intro {
    padding: 1.5rem 1rem 2rem;
  }
}
</style>