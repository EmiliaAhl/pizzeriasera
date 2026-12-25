<script setup>
//Hämtar DividerItem componenten från separat fil
import DividerItem from './DividerItem.vue'
</script>

<template>
  <!--
    For loop som går igenom alla kategorier i kategorier.json
    Detta låter oss använda samma html kod en gång, istället för att kopiera
    för varje mat kategori

    Key är den attribut som är unikt identifierande för varje objekt
  -->
  <section v-for="kategori in kategorier" :key="kategori.namn">
    <div class="p-5 d-flex align-items-center flex-column">
      <div>
        <!--Vi kan hämta värden från JavaScript genom att kalla den mellan två {}-->
        <h2 class="h3 text-center">{{ kategori.namn }}</h2>
        <!--Om objektet innehåller attributen standard, så visas priserna-->
        <p v-if="kategori.standard" class="text-center">
          Standard {{ kategori.standard }}:-<br />
          Familj {{ kategori.familj }}:-<br />
          Barn {{ kategori.barn }}:-
        </p>
        <!--Om objektet innehåller attributen subnamn, så visas istället denna-->
        <p v-else-if="kategori.subnamn" class="text-center">
          {{ kategori.subnamn }}
        </p>
      </div>
      <!--Gör en for loop som går igenom varje pizza i nuvarande kategori-->
      <div class="p-2 text-center" v-for="pizza in importedPizzas[kategori.id]" :key="pizza.id">
        <div class="d-flex flex-row justify-content-center">
          <div>
            <h3 class="p-1 h4 text-center">{{ pizza.id }} - {{ pizza.namn }}</h3>
            <!--Visar ingredienserna-->
            <p class="text-center">{{ pizza.info }}</p>
          </div>
          <!--@click berättar är vues version av onClick(). Funktionen körs alltså när användaren trycker på knappen-->
          <button @click="visaNaringsvarden(pizza)" class="btn btn-danger btn-naring ms-2">
            <!--Om openMenyId har samma id som pizzan så visas en pil upp, annars en pil ned (pil genererad med html entitets kod)-->
            {{ openMenyId === pizza.id ? '&uarr;' : '&darr;' }}
          </button>
        </div>
        <!--
          Om openMenyId är samma värde som pizzans id visas dess näringsvärde
          Detta innebär även att endast en meny kan vara öppen åt gången
        -->
        <div v-if="openMenyId === pizza.id">
          <h4 class="p-2">Näringsvärden</h4>
          <div>
            <!--Knappar för att välja storlek av pizza-->
            <div class="btn-group" role="group" :aria-label="'Välj storlek för ' + pizza.namn">
              <!--
                När man trycker på knappen så ändras variabeln valdStorlek till den knappens storlek.
                Vidare så ändras knappens utseende för att göra det tydligare för användaren vilken storlek som är vald
              -->
              <button
                type="button"
                class="btn"
                :class="valdStorlek === 'barn' ? 'btn-light' : 'btn-outline-light'"
                @click="valdStorlek = 'barn'"
              >
                Barn
              </button>
              <button
                type="button"
                class="btn"
                :class="valdStorlek === 'standard' ? 'btn-light' : 'btn-outline-light'"
                @click="valdStorlek = 'standard'"
              >
                Standard
              </button>
              <button
                type="button"
                class="btn"
                :class="valdStorlek === 'familj' ? 'btn-light' : 'btn-outline-light'"
                @click="valdStorlek = 'familj'"
              >
                Familj
              </button>
            </div>
          </div>
          <!--Om den behöver mer tid för att hämta info visas detta meddelandet-->
          <p v-if="laddarNaringsvarden">Hämtar näringsvärden...</p>
          <!--Visar felmeddelande-->
          <p v-if="berakningFel[pizza.id]" class="text-warning">
            {{ berakningFel[pizza.id] }}
          </p>
          <!--Visar näringsvärdena för pizzan-->
          <div v-if="naringsvarden[pizza.id]">
            <div class="m-3">
              <!--Går igenom och visar varje näringsvärde-->
              <p class="text-center" v-for="falt in naringsfalt" :key="falt.key">
                {{ falt.namn }}: {{ visaVarde(naringsvarden[pizza.id][falt.key]) }} {{ falt.enhet }}
              </p>
            </div>
            <p class="small">
              Näringsvärdena är uppskattningar baserade på Livsmedelsverkets databas.
            </p>
          </div>
        </div>
      </div>
    </div>
    <!--Vill inte ha en divider längst ned på sidan, utan endast mellan kategorier-->
    <div v-if="kategori.id !== 'lasagne'">
      <DividerItem />
    </div>
  </section>
  <section>
    <!--Skapar en liten ruta som alltid finns längst ned till höger med telefonnummret-->
    <div class="kontakt-ruta position-fixed bottom-0 end-0 m-3 p-3">
      <p class="text-center m-0">Beställ nu</p>
      <p class="text-center m-0">031 - 23 03 99</p>
    </div>
  </section>
</template>
<script>
//Importerar json filer med pizza informationen
import importedPizzas from '../assets/data/pizza.json'
import kategorier from '../assets/data/kategorier.json'
import ingredienserData from '../assets/data/naringsvarden.json'

//Sparar api adressen i en variabel för att enklare kunna kalla senare
const API_URL = 'https://dataportal.livsmedelsverket.se/livsmedel/api/v1'

export default {
  name: 'Meny',

  data() {
    return {
      //Innehåller pizzorna
      importedPizzas,

      //Innehåller kategorierna
      kategorier,

      //Innehåller ingredienserna
      ingredienserData,

      //Vilken pizzas meny är öppen
      openMenyId: null,

      //Vilket storlek ska visas för näringsvärden
      valdStorlek: 'standard',

      //Resultat från näringsvärde uträkning
      naringsvarden: {},

      //Sparade API svar sorterade efter livsmedelsnummer så de inte behöver hämtas igen
      apiCache: {},

      //Felmeddelanden
      berakningFel: {},

      //Håller kolla på om vi väntar på svar från API
      laddarNaringsvarden: false,

      //De näringsvärden vi vill se
      naringsfalt: [
        { key: 'kcal', namn: 'Energi', enhet: 'kcal' },
        { key: 'kj', namn: 'Energi', enhet: 'kJ' },
        { key: 'fett', namn: 'Fett', enhet: 'g' },
        { key: 'mattatFett', namn: 'Mättat fett', enhet: 'g' },
        { key: 'kolhydrater', namn: 'Kolhydrater', enhet: 'g' },
        { key: 'sockerarter', namn: 'Sockerarter', enhet: 'g' },
        { key: 'protein', namn: 'Protein', enhet: 'g' },
        { key: 'salt', namn: 'Salt', enhet: 'g' },
      ],
    }
  },

  methods: {
    //Hämtar näringsvärden från Livsmedelsverkets API utifrån livsmedelsnummer. Använder async då anropen tar tid
    async hamtaNaringsvarden(livsmedelsnummer) {
      //Kollar i apiCache om vi redan har hämtat livsmedlet vilket gör sidan snabbare
      if (this.apiCache[livsmedelsnummer]) {
        return this.apiCache[livsmedelsnummer]
      }

      //Bygger ihop API adressen vi ska använda
      const url = `${API_URL}/livsmedel/${livsmedelsnummer}/naringsvarden?sprak=1`

      //Vi hämtar informationen från API (fetch) och väntar (await) på svaret innan vi går vidare
      const response = await fetch(url)

      //Kontrollera om API-anropet lyckades. Om inte avbryts funktionen och skickar felet till catch
      if (!response.ok) {
        throw new Error(`Kunde inte hämta livsmedel ${livsmedelsnummer}`)
      }

      //Omvandlar svaret till Javascript objekt
      const data = await response.json()

      //Sparar resultatet i cachen så att vi inte behöver hämta det igen
      this.apiCache[livsmedelsnummer] = data

      return data
    },

    //Hämtar ett näringsvärde ur API-svaret
    hittaNaringsvarde(rader, namnRegex, euroFIRkod) {
      //Försöker först hitta näringsämnet via dess namn
      let rad = rader.find((post) => namnRegex.test(post.namn || ''))

      //Om namnet inte hittas används EuroFIR-koden
      if (!rad) {
        rad = rader.find((post) => post.euroFIRkod === euroFIRkod)
      }

      //Om näringsvärdet inte kan hittas via namn eller EuroFIR koden så returneras null
      if (!rad || rad.varde === null || rad.varde === undefined) {
        return null
      }

      //Omvandlar värdet till ett nummer och byter ut kommatecken till punkter
      //Behöver omvandla till punkter då JavaScript använder detta istället för kommatecken
      const varde = Number(String(rad.varde).replace(',', '.'))

      //Dubbelkollar så att nummret är giltigt, annars returneras null
      return Number.isFinite(varde) ? varde : null
    },

    //Hämtar ut de näringsämnena vi behöver med hjälp av ovanstående funktion
    plockaUtNaringsvarden(rader) {
      return {
        kcal: this.hittaNaringsvarde(rader, /energi.*kcal/i, 'ENERC'),

        kj: this.hittaNaringsvarde(rader, /energi.*kj/i, 'ENERC_KJ'),

        fett: this.hittaNaringsvarde(rader, /^fett$/i, 'FAT'),

        mattatFett: this.hittaNaringsvarde(rader, /fettsyror.*mättade/i, 'FASAT'),

        kolhydrater: this.hittaNaringsvarde(rader, /^kolhydrater/i, 'CHOCDF'),

        sockerarter: this.hittaNaringsvarde(rader, /sockerarter/i, 'SUGAR'),

        protein: this.hittaNaringsvarde(rader, /^protein/i, 'PROCNT'),

        salt: this.hittaNaringsvarde(rader, /^salt/i, 'SALT'),
      }
    },

    //Öppnar eller stänger pizzans näringsmeny. Skickas med pizza objektet
    async visaNaringsvarden(pizza) {
      //Hämtar pizzans ID från argumentet vilket gör koden lättare att läsa
      const key = pizza.id

      //Stänger menyn om samma pizza klickas igen
      if (this.openMenyId === key) {
        this.openMenyId = null
        return
      }

      //Öppnar den valda pizzan
      this.openMenyId = key

      //Återställer vald storlek, vill att den alltid ska visa standard först
      this.valdStorlek = 'standard'

      //Kontrollerar om pizzan redan har beräknats i vilket fall den inte behöver räknas igen
      if (this.naringsvarden[key]) {
        return
      }

      //Beräknar pizzans näringsvärden
      await this.beraknaPizza(pizza, key)
    },

    //Beräknar samtliga näringsvärden för en pizza
    async beraknaPizza(pizza, key) {
      //Ändrar så att näringsvärdena visas istället för information om att sidan laddar
      this.laddarNaringsvarden = true

      //Nollställer eventuella tidigare felmeddelanden
      this.berakningFel[key] = null

      //Skapar ett objekt för totalen hos varje näringsämne
      const totalsumma = {
        kcal: 0,
        kj: 0,
        fett: 0,
        mattatFett: 0,
        kolhydrater: 0,
        sockerarter: 0,
        protein: 0,
        salt: 0,
      }

      //Håller reda på om alla ingredienser har värde för varje näringsämne
      const komplettaVarden = {}

      this.naringsfalt.forEach((falt) => {
        komplettaVarden[falt.key] = true
      })

      try {
        //Gå igenom alla ingredienser i pizzan
        for (const namn of pizza.ingredienser) {
          //Hitta ingrediensen i naringsvarden.json
          const ingrediens = this.ingredienserData.ingredienser[namn]

          //Kontrollera att ingrediensen finns
          if (!ingrediens) {
            throw new Error(`Ingrediensen ${namn} saknas i naringsvarden.json`)
          }

          //Hämta gramvikten
          const gram = ingrediens.gram

          //Hämta livsmedelsnumret
          const nummer = ingrediens.livsmedelsnummer

          //Kontrollera att livsmedelsnumret finns
          if (nummer === null || nummer === undefined) {
            throw new Error(`Livsmedelsnummer saknas för ${namn}`)
          }

          //Hämta näringsvärden från API eller cache
          const rader = await this.hamtaNaringsvarden(nummer)

          //Plocka ut de näringsämnen vi vill använda
          const varden = this.plockaUtNaringsvarden(rader)

          //Räkna ut näringsvärdet baserat på ingrediensens gramvikt
          this.naringsfalt.forEach((falt) => {
            const varde = varden[falt.key]

            if (varde === null) {
              komplettaVarden[falt.key] = false
              return
            }

            totalsumma[falt.key] += varde * (gram / 100)
          })
        }

        //Avrunda till två decimaler.
        //Om något värde saknas visas null i stället för en missvisande summa.
        this.naringsvarden[key] = {}

        this.naringsfalt.forEach((falt) => {
          this.naringsvarden[key][falt.key] = komplettaVarden[falt.key]
            ? Math.round(totalsumma[falt.key] * 100) / 100
            : null
        })
      } catch (error) {
        console.error('Fel vid näringsberäkning:', error)

        this.berakningFel[key] = 'Kunde inte hämta näringsvärden. Försök igen.'
      } finally {
        this.laddarNaringsvarden = false
      }
    },

    //Visar näringsvärdet för vald storlek
    visaVarde(varde) {
      if (varde === null || varde === undefined) {
        return 'Saknas'
      }

      const faktor = this.ingredienserData.storlekar[this.valdStorlek] ?? 1

      const resultat = varde * faktor

      return (Math.round(resultat * 10) / 10).toString()
    },
  },
}
</script>

<style>
section {
  background-color: #3f1412;
}

.kontakt-ruta {
  background-color: #53211e;
  border: 0.3rem solid #702925;
}

.btn-naring {
  border-radius: 50%;
  height: 3rem;
  width: 3rem;
}
</style>
