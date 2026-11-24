<template>
  <div class="burger">
    <div>
      <h3> {{ burger.name }}</h3>
      <img v-bind:src="burger.image" v-bind:alt="burger.name">
      <ul>
        <li>{{ burger.content1 }}</li>
        <li>{{ burger.content2 }}</li>
        <li>{{ burger.content3 }}</li>
        <li>{{ burger.content4 }}</li>
        <li><span class="laktosfri">{{ burger.content5 }}</span></li>
        <li>{{ burger.content6 }}</li>
        <li>{{ burger.cals }} kcal</li>
      </ul>
      <div class="antal">
        <button v-on:click="decreaseAmount">-</button>
        <p>Antal {{ amountOrdered }}</p>
        <button v-on:click="increaseAmount">+</button>
      </div>
    </div>
  </div>
  <!--
  <div class="burger bigsmash">
                        <h3>Big Smash 750g</h3>
                        <img src="https://png.pngtree.com/png-vector/20250512/ourmid/pngtree-juicy-double-cheeseburger-with-melted-cheese-and-splashing-sauce-png-image_16228821.png" alt="Big Smash 750g">
                        <ul>
                            <li>750g extraSMASHAT kött</li>
                            <li>5x cheddar</li>
                            <li>Extra mycket Shackes tryffelmajjjo</li>
                            <li>Massvis med bacon</li>
                            <li>100% <span class="laktosfri">laktosfri</span></li>
                            <li>Inga konstigheter, bara äkta SMASH!</li>
                        </ul>
                </div>
              -->

</template>

<script>
export default {
  name: 'OneBurger',
  props: {
    burger: Object
  },
  data: function () {
    return {
      amountOrdered: 0,
    }
  },
  methods: {                      //inspiration från spinner-föreläsningen, tog hjälp av copilot för att 
    decreaseAmount() {            //fatta vart jag skulle lägga funktionen :)
      if (this.amountOrdered > 0) {
        this.amountOrdered -= 1
        this.$emit('orderedBurger', {
          name: this.burger.name,
          amount: this.amountOrdered
        });
      }
    },
    increaseAmount() {
      this.amountOrdered += 1
      this.$emit('orderedBurger', {
        name: this.burger.name,
        amount: this.amountOrdered
      })
    }
  }
}
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>
  .laktosfri {
    color:#e0f354;
    font-weight: bold;
  }

  #meny {
    color: white;
    background-color: #fd550a;
  }
  .wrapper {
    display: grid;
    grid-gap: 10px;
    grid-template-columns: 33% 33% 33%;
    justify-content: center;
    padding: 20px;
    background-color: hsl(56, 100%, 88%);
    color: #fd550a;
  }

  .burger {
    background-color: #fd550a;
    color: #015d47;
    border-radius: 5px;
    padding: 20px;
    font-size: 100%;
  }

  /* centrerar bilderna i kolumnerna (hjälp från ai) */
  .burger img {
    display: block;
    width: 250px;
    height: 250px;
    object-fit: contain;
    margin-inline: auto;
  }
  .antal {
    display: flex;
    align-items: center;
  }
</style>