<template>
<header class="header">
            <img src="https://images.musement.com/cover/0097/12/sweden-uppsala-2-resized-jpg_header-9611966.jpeg" class="background-image">
            <h1>Schackes Burger <br> När du känner för<br>en äkta SMASH</h1>
        </header>
        <section id="meny" style="border: 10px dashed #015d47; padding: 50px;">
            <h2>Vår smashiga meny! Shacke approved</h2> <!-- Meny -->
            <p>Välkommen att testa vår bästsäljare: TurboSmash! som vunnit alla priser på internationella SMASHburgar-tävlingar.</p>
            
            <div class="wrapper">
              <Burger
                v-for="burger in burgers"
                :key="burger.name"
                :burger="burger"
                v-on:orderedBurger="addToOrder($event)"
              />
            </div>

            <!--
            <div class="wrapper">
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
                <div class="burger shackeoriginal">
                        <h3>Shacke Original 200g</h3>
                        <img src="https://www-static.hotsmashburger.se/wp-content/uploads/2023/08/3435773794.png" alt="Big Smash 750g">
                        <ul>
                            <li>2x100g extraSMASHAT kött</li>
                            <li>2x cheddar</li>
                            <li>Jalapeñomajjo med extra STING</li>
                            <li>Bacon</li>
                            <li>100% <span class="laktosfri">laktosfri</span></li>
                            <li>Inga konstigheter, bara äkta SMASH!</li>
                        </ul>
                </div>
                <div class="burger chickenshacke">
                        <h3>Chicken Shacke</h3>
                        <img src="https://png.pngtree.com/png-vector/20250217/ourmid/pngtree-fresh-chicken-burger-and-crispy-with-french-fries-tomato-png-image_15505145.png" alt="Big Smash 750g">
                        <ul>
                            <li>Extra krispig kyckling</li>
                            <li>Massa örter</li>
                            <li>Lite karamellig i smaken</li>
                            <li>Ej SMASHAD</li>
                            <li>100% <span class="laktosfri">laktosfri</span></li>
                            <li>Inga konstigheter, bara äkta SMASH!</li>
                        </ul>
                </div>
            </div>
          -->
        </section>
        <section id="leverans" style="border: 10px dashed #015d47; padding: 50px; border-top: 0px;">
            <h2>Leveransinformation</h2> <!-- Leveransrubrik -->
            <p>
                <label for="namn">Namn</label><br>
                <input type="text" id="namn" v-model="namn" required="required" placeholder="För- och efternamn">
            </p>
            <p>
                <label for="email">E-mail</label><br>
                <input type="email" id="email" v-model="email" required="required" placeholder="E-mailadress">
            </p>

            <div class="map-container">
                <div id="map" v-on:click="setLocation">
                    <div id="dots">
                        <div v-bind:style="{left: location.x + 'px', top: location.y + 'px'}">
                            T
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <section id="betalmetoder" style="border: 10px dashed #015d47; padding: 50px; border-top: 0px;">
            <h2> Betalningsalternativ </h2>
            <p>
                <label for="betlningsmetod">Betalningsalternativ</label><br>
                <select id="betalningsmetod" v-model="betalningsmetod">
                    <option selected="selected">Kort</option>
                    <option>Swish</option>
                    <option>Apple Pay</option>
                    <option>Betala på plats</option>
                </select>
            </p>
        </section>
        <section id="kön" style="padding: 50px; border-top: 0px; border-bottom: 0px;">
            <h2>Kundinformation</h2>
            <fieldset>
                <legend>Välj det alternativ som passar bäst in på dig</legend>
                <div>
                    <input type="radio" id="man" v-model="gender" value="man" checked />
                    <label for="man">Man</label>
                </div>
                <div>
                    <input type="radio" id="kvinna" v-model="gender" value="kvinna">
                    <label for="kvinna">Kvinna</label>
                </div>
                <div>
                    <input type="radio" id="annat" v-model="gender" value="annat">
                    <label for="annat">Annat/Vill inte ange</label>
                </div>
            </fieldset>
        </section>
        
        <div class="add-item-form">
          <button class="orderButton" v-on:click="logItem()">
            SMASH!
          </button>
        </div>

        <!--
        <section class="beställningsknapp" style="margin: 0px 50px 10px 50px;">
            <button type="submit">
                <img src="https://gallery.yopriceville.com/downloadfullsize/send/28045" style="width: 20px">
                Beställ smash!
            </button>
        </section>
        -->

        <section id="öppettider" style="padding: 50px">
            <h2>Öppettider</h2>
             <p>Om du tror att det är stängt: INTE IDAG. Vi är alltid öppna!</p>
        </section>
        <hr>
        <footer>
            <p>&copy; SuperBRA</p>
        </footer>
</template>

<script>
import Burger from '../components/OneBurger.vue'
import io from 'socket.io-client'
import menu from '../assets/menu.json'

const socket = io("localhost:3000");

function MenuItem (name, img, c1, c2, c3, c4, c5, c6, cals) {
  this.name = name;
  this.image = img;
  this.content1 = c1;
  this.content2 = c2;
  this.content3 = c3;
  this.content4 = c4;
  this.content5 = c5;
  this.content6 = c6;
  this.cals = cals;
}

const burgers = [
  new MenuItem("Big Smash 750g", 
  "https://png.pngtree.com/png-vector/20250512/ourmid/pngtree-juicy-double-cheeseburger-with-melted-cheese-and-splashing-sauce-png-image_16228821.png",
  "750g extraSMASHAT kött", "5x cheddar", "Extra mycket Shackes Jalapeñomajjjjo", "Massvis med bacon", "100% laktosfri", "Inga konstigheter, bara äkta SMASH!", "2450 kCal"),
  new MenuItem("Shacke Original 200g", 
  "https://www-static.hotsmashburger.se/wp-content/uploads/2023/08/3435773794.png",
  "2x100g extraSMASHAT kött", "2x cheddar", "Jalapeñomajjjjo med extra STING", "Bacon", "100% laktosfri", "Inga konstigheter, bara äkta SMASH!", "850 kCal"),
  new MenuItem("Chicken Shacke", 
  "https://png.pngtree.com/png-vector/20250217/ourmid/pngtree-fresh-chicken-burger-and-crispy-with-french-fries-tomato-png-image_15505145.png",
  "Extra krispig kyckling", "Massa örter", "Lite karamellig i smaken", "Ej SMASHAD", "50% laktosfri", "Inga konstigheter, bara äkta SMASH!", "500 kCal")
];

export default {
  name: 'HomeView',
  components: {
    Burger
  },
  data: function () {
    return {
      burgers: menu,
      selected: '',
      namn: '',
      email: '',
      gender: 'Man',
      betalningsmetod: 'Kort',
      orderedBurgers: {},
      location: {
        x: 0,
        y: 0
      }
    }
  },
  methods: {
    getOrderNumber: function () {
      return Math.floor(Math.random()*100000);
    },
    setLocation: function (event) {
      var offset = {x: event.currentTarget.getBoundingClientRect().left,
                    y: event.currentTarget.getBoundingClientRect().top};
      this.location = {
        x: event.clientX - 10 - offset.x,
        y: event.clientY - 10 - offset.y
      };
    },

    addToOrder: function(event) {
        if (event.amount === 0) {
            delete this.orderedBurgers[event.name];
        } else {
            this.orderedBurgers[event.name] = event.amount;
        }
    },

    //Skriver ut valda burgaren i konsolen när man klickar på knappen.
    //Flyttade selected = '' hit för att inte rensa innan man hinner trycka på knappen.
    logItem: function() {
        if (this.selected) {
            console.log("Beställning:", this.selected)
        } else {
            console.log("Ingen SMASH!")
        }
        socket.emit("addOrder", { orderId: this.getOrderNumber(),
                                details: { 
                                    x: this.location.x,
                                    y: this.location.y
                                },
                                orderItems: this.orderedBurgers,
                                personalInfo: {
                                    name: this.namn, 
                                    mail: this.email,
                                    betalning: this.betalningsmetod,
                                    kön: this.gender

                                }
                              });
        this.selected = ''
    }
  }
}

</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Agbalumo&family=Cormorant:wght@700&display=swap');
body {
    font-family: arial, sans-serif;
    font-size: 15pt;
}

p {
    color: #015d47;
}

h1 {
    font-family: 'Agbalumo';
    font-size: 36pt;
}
h2 {
    font-family: 'Agbalumo';
    font-size: 24pt;
    text-shadow: 1px 1px 1px #e0f354;
    color:#015d47
}
main, footer, nav ul {
    max-width: 40rem;
    margin: 0 auto 0 auto;
}
main {
    background-color: bisque;
}

/* nav ul li {
    display: inline-block;
    background-color: grey;
    padding: 1em;
    margin: 1em;
} */

/*header h1 {
    width:40rem;
    margin: 0 auto;
    text-align: center;
}
*/
/*header {
    background-image: url("https://images.musement.com/cover/0097/12/sweden-uppsala-2-resized-jpg_header-9611966.jpeg");
    background-size: cover;
    background-position: 0px -70px;
    overflow: hidden;
    /* väljer dessa värden på w och h, tycker det blev snyggare än w 100% och h auto */
   /* width: auto;
    height: 200px;
    opacity: 0.5;
    padding: 50px;
}*/

/*
Tog hjälp av Gemini för att få till headern så att inte texten också var transparent.
Lade till bilden som img i html istället för att köra i headern i CSS.
Lade header i html till en class "header" och lade till klassen "background-image" för img.
*/

.header {
    position: relative;
    height: 300px;
    background-color: #fd550a;
}

.background-image {
    width: 100%;
    height: 100%;
    opacity: 0.5;
    display: flex;
    object-fit: cover;
    object-position: center 30%;
}

h1{
    position: absolute;
    top: 40%;
    left: 50%;
    transform: translate(-50%, -50%);
    color: #015d47;
    font-size: 36pt;
    text-align: center;
    width: 90%;
    text-shadow: 4px 4px 4px #e0f354;
}
nav ul {
    display: grid;
    grid-template-columns: repeat(auto-fill, 9.25em);
    gap: 1em;
    padding: 0;
}

nav li {
    display: block;
    background-color: grey;
    padding: 1em;
}

.Very-good {
    color: green;
}

.Master {
    color: green;
    font-weight: bold;
}

.laktosfri {
    color:#e0f354;
    font-weight: bold;
}

#meny {
    color: white;
    background-color: #fd550a;
}
button:hover {
    color: #015d47;
    background-color: #e0f354;
    cursor: pointer;
}
button {
    background-color: #015d47;
    color: #e0f354;
    margin: 0px 10px 0px 10px;
}

.orderButton {
  background-image: url('https://gallery.yopriceville.com/downloadfullsize/send/28045');
  background-repeat: no-repeat;
  background-size: 1.5rem 1.5rem;
  padding-left: 25px;
  height: 2rem;
  width: 6rem;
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

.map-container {
    width: auto;
    height: 400px;
    overflow: scroll;
}

#map {
    width: 1920px;
    height: 1078px;
    background: url("/img/polacks.jpg");
  }
</style>