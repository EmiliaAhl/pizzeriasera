<template>
  <section class="d-flex align-items-center flex-column p-4">
    <img class="omOssBild" src="../assets/omoss.webp" alt="man som tar ut pizza från pizzaugn" />
    <h2 class="h4 text-center mt-5 mb-2">Om oss</h2>
    <p class="text-center">
      Välkommen till vår familjepizzeria!
      <br /><br />Vi är en familjeägd pizzeria där god mat, gemenskap och omtanke alltid står i
      centrum. För oss är det viktigt att varje gäst känner sig välkommen, nästan som hemma.
      <br /><br />Pizzerian drivs med kärlek och engagemang från hela familjen. Vi lägger stor vikt
      vid att laga god mat, använda fina råvaror och ge våra gäster ett trevligt bemötande – varje
      gång. <br /><br />Vi tror att de bästa måltiderna är de som delas med familj och vänner.
      Därför vill vi vara mer än bara en pizzeria. Vi vill vara en naturlig mötesplats i området,
      där grannar, familjer och vänner kan samlas över en riktigt god pizza. <br /><br />Vi är
      otroligt tacksamma för alla våra kunder som väljer att komma tillbaka och för att ni är med
      och gör vår lilla pizzeria till något alldeles extra. <br /><br />Hos oss bakas varje pizza
      med kärlek och serveras med ett leende! <br /><br />Varmt välkomna till oss – från vår familj
      till er!
    </p>
  </section>
</template>

<script>
export default {
  name: 'Meny',
}
</script>

<style>
section {
  background-color: #3f1412;
}

@media (max-width: 600px) {
  .omOssBild {
    width: 80%;
  }
}
</style>
