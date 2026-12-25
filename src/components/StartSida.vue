<script setup>
import DividerItem from './DividerItem.vue'
</script>

<template>
  <section class="hero p-5 d-flex flex-column align-items-center justify-content-center">
    <div>
      <h2 class="h1 m-4 text-center sera-font">Pizzeria Sera</h2>
      <h3 class="text-center fw-bold h4">Njut av autentiska smaker på Pizzeria Sera i Göteborg!</h3>
      <p class="text-center">
        Utforska vår varierade meny för en smakrik upplevelse. Välkommen till vår pizzeria i hjärtat
        av Göteborg.
      </p>
    </div>
    <div class="m-3 d-flex align-content-center flex-column flex-lg-row">
      <button class="btn btn-primary m-4 m-lg-2">
        <a class="nav-link" href="#/Meny"> Se menyn </a>
      </button>
      <button class="btn btn-danger m-2">
        Beställ <br />
        031 - 23 03 99
      </button>
    </div>
  </section>
  <section class="py-5">
    <div>
      <h2 class="h3 text-center">Dagens Lunch</h2>
      <h3 class="h5 text-center">Vardagar kl. 11-14</h3>
    </div>
    <p class="m-4 text-center">
      Gäller Pizza nr. 1-35, Sallad, Kebab, Hamburgare, och Lasagne <br />inkl. smör, bröd, dricka,
      och sallad
    </p>
    <p class="text-center">120:- inklusive dricka <br />115:- avhämtning</p>
  </section>
  <DividerItem></DividerItem>
  <section class="pt-1 pb-5">
    <h2 class="h3 text-center p-4">Kundomdömen</h2>
    <div class="row">
      <div class="d-flex col-12 col-lg justify-content-center align-content-center">
        <img class="comment me-4" src="../assets/kommentar.png" alt="pratbubbla" />
        <div>
          <p>Fantastisk service och god mat. <br />Rekommenderar starkt!<br />Anna</p>
        </div>
      </div>
      <div class="my-4 col-12 col-lg d-flex justify-content-center align-content-center">
        <img class="comment me-4" src="../assets/kommentar.png" alt="pratbubbla" />
        <div>
          <p>
            Snabb levereans och generösa portioner. <br />Kommer definitivt att beställa igen!<br />Erik
          </p>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'StartSida',
}
</script>

<style>
section {
  background-color: #3f1412;
}

.sera-font {
  font-family: 'Noto';
}

.hero {
  background-image: url('../assets/hero.webp');
}

.comment {
  max-height: 3rem;
}
</style>
