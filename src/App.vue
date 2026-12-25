<script setup>
import { ref, computed } from 'vue'

import StartSida from './components/StartSida.vue'
import Meny from './components/Meny.vue'
import OmOss from './components/OmOss.vue'
import NotFound from './components/NotFound.vue'

//Kopplar ihop vilken sida som ska visas för de olika sökvägarna
const routes = {
  '/': StartSida,
  '/OmOss': OmOss,
  '/Meny': Meny,
}

//Håller koll på vart användaren är nu. Ref() gör värdet reaktivt och låter hemsidan uppdateras
const currentPath = ref(window.location.hash)

//Lyssnar efter förändringar i hash delen av url. När denna ändras uppdateras currentPath
window.addEventListener('hashchange', () => {
  currentPath.value = window.location.hash
})

//Väljer vilken komponent som ska visas
//Använder slice för att ta bort # i början så att mina sökvägar stämmer
//Om resultatet då blir tomt (som för startsidan) så läggs ett '/' till
//Om det saknas matchande värde i routes visas en Page Not Found sida
const currentView = computed(() => {
  return routes[currentPath.value.slice(1) || '/'] || NotFound
})
</script>

<template>
  <body>
    <header>
      <!--Skapar header och footer i denna fil, eftersom att den ska vara samma oavsett vilken sida-->
      <nav class="navbar navbar-expand-lg navbar-dark px-3 px-lg-5 py-2">
        <a class="navbar-brand" href="#/">
          <h1 class="sera-font m-0">Pizzeria Sera</h1>
        </a>
        <button
          class="navbar-toggler"
          type="button"
          data-bs-toggle="collapse"
          data-bs-target="#navbarContent"
          aria-controls="navbarContent"
          aria-expanded="false"
          aria-label="Öppna navigering"
        >
          <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarContent">
          <ul class="navbar-nav ms-auto nav-underline">
            <li class="nav-item">
              <!--Genom att ha :class så kan vi dynamiskt ändra vilken länk som har 'active' klassen och därmed
              är understräckad. Detta gör det tydligare för användaren vart de är på hemsidan-->
              <a
                class="nav-link"
                :class="{ active: currentPath === '#/' || currentPath === '' }"
                href="#/"
                >Hem</a
              >
            </li>
            <li class="nav-item">
              <a class="nav-link" :class="{ active: currentPath === '#/Meny' }" href="#/Meny"
                >Meny</a
              >
            </li>
            <li class="nav-item">
              <a class="nav-link" :class="{ active: currentPath === '#/OmOss' }" href="#/OmOss"
                >Om oss</a
              >
            </li>
          </ul>
        </div>
      </nav>
    </header>
    <!--Dynamisk komponent som gör att sidan faktiskt visas på skärmen
    Vue byter komponent beroende på currentView värde-->
    <component :is="currentView" />
    <footer class="container-fluid py-2">
      <div class="row text-center g-4">
        <section
          class="order-3 order-lg-1 col-12 col-lg-4 d-flex justify-content-center align-items-center flex-column position-relative"
        >
          <h2 class="h1 sera-font">Pizzeria Sera</h2>
          <p class="sera-font">Pizza - Kebab - Sallad - Hamburgare - Lasagne</p>
          <img
            class="position-absolute spinning-logo"
            src="./assets/cola.gif"
            alt="Coca-Cola logo spinning"
          />
        </section>
        <section
          class="order-1 order-lg-2 col-12 col-lg-4 d-flex justify-content-center align-items-center flex-column"
        >
          <h2 class="text-center h4">Kontakt</h2>
          <div class="m-3 d-flex justify-content-center align-items-center">
            <img class="icon pe-3" src="./assets/telefon.png" alt="telefon" />
            <p class="text-center m-0">031 - 23 03 99</p>
          </div>
          <div class="d-flex justify-content-center align-items-center">
            <img class="icon pe-3" src="./assets/plats.png" alt="plats" />
            <a
              target="_blank"
              class="text-center m-0 nav-link"
              href="https://maps.app.goo.gl/mq3ByVprcLc1qsoA8"
              >Nansensgatan 1<br />417 19 Göteborg</a
            >
          </div>
        </section>
        <section
          class="py-5 py-lg-1 order-2 order-lg-3 col-12 col-lg-4 d-flex justify-content-center align-items-center flex-column"
        >
          <h2 class="text-center h4 m-0">Öppettider</h2>
          <div class="p-3">
            <h3 class="text-center h5 m-0">Måndag - Fredag</h3>
            <p class="text-center m-0">11.00 - 21.00</p>
          </div>
          <div>
            <h3 class="text-center h5 m-0">Lördag - Söndag</h3>
            <p class="text-center m-0">12.00 - 21.00</p>
          </div>
        </section>
      </div>
    </footer>
  </body>
</template>

<style scoped>
body {
  color: white;
}

header {
  background-color: #00027c;
}

.sera-font {
  font-family: 'Noto';
}

footer section {
  background-color: #53211e;
}

footer {
  background-color: #53211e;
  background-size: 3.5rem;
  border: 0.3rem solid #702925;
}

.icon {
  max-height: 2rem;
}

.spinning-logo {
  height: 3rem;
  bottom: 0%;
  left: 0%;
}
</style>
