<script setup>
import { ref } from 'vue';
let movies = [
  {
    title: 'Дюна: Частина третя',
    genre: 'пригоди, фантастика, екшн, драма',
    price: 180,
    poster: '/images/duna.webp',
  },
  {
    title: 'Голодні ігри: Світанок перед Жнивами',
    genre: 'фентезі, екшн, фантастика',
    price: 190,
    poster: '/images/golodni.webp',
  },
  {
    title: 'Месники: Сходження Доктора Дума',
    genre: 'фантастика, екшн',
    price: 180,
    poster: '/images/mesniki.webp',
  }]

let selectedMovie = ref(0);
let time = ref('14:00');
let count = ref(1);

let tickets = ref(
    [
      {'14:00': 20, '16:00': 5, '18:00': 9, '20:00': 3},
      {'14:00': 10, '16:00': 2, '18:00': 0, '20:00': 1},
      {'14:00': 12, '16:00': 6, '18:00': 2, '20:00': 0},
    ]
)

function selectMovie(index){
  selectedMovie.value = index;
  count.value = 1;
}
function selectTime(newTime){
  time.value = newTime;
  count.value = 1;
}
function increase(){
  if(count.value < 6 && count.value < tickets.value[selectedMovie.value][time.value]){
    count.value++;
  }
}
function decrease(){
  if(count.value > 1){
    count.value--;
  }
}
let message = '';
function reserve(){
  let movie = movies[selectedMovie.value];
  let seats = tickets.value[selectedMovie.value][time.value];
  if(message !== "" || count.value > seats){
    return;
  }tickets.value[selectedMovie.value][time.value] -= count.value;

  message = `${movie.title}|${time.value}|Квитків: ${count.value}|Сума: ${count.value * movie.price}грн.`;
}


</script>

<template>
  <main class = "cinema">
    <h1>My CINEMA</h1>
    <p class = "subtitle">Бронювання квитків</p>

    <div class = "movie-buttons">
      <button type = "button" v-on:click="selectMovie(0)">Dune</button>
      <button type = "button" v-on:click="selectMovie(1)">Hunger Games</button>
      <button type = "button" v-on:click="selectMovie(2)">Avengers</button>
    </div>


    <article class = "cinema-card">
      <img v-bind:src="movies[selectedMovie].poster" class = "poster">

      <section class = "details">
        <h2>{{ movies[selectedMovie].title }}</h2>
        <p>{{ movies[selectedMovie].genre }}</p>
        <p class = "price">{{  movies[selectedMovie].price }} грн / квиток</p>

        <h3>Оберіть сеанс</h3>
        <div class = "session">
          <button type = "button" @click="selectTime('14:00')">14:00</button>
          <button type = "button" @click="selectTime('16:00')">16:00</button>
          <button type = "button" @click="selectTime('18:00')">18:00</button>
          <button type = "button" @click="selectTime('20:00')">20:00</button>
        </div>

        <p>Обраний час: {{ time }}</p>
        <p v-if="tickets[selectedMovie][time] === 0" class = "status sold">Квитки продано</p>
        <p v-else-if="tickets[selectedMovie][time] <= 5" class = "status low">Мало квитків: {{ tickets[selectedMovie][time] }} шт.</p>
        <p v-else class="status in-stock">Вільних місць: {{ tickets[selectedMovie][time] }} шт.</p>

        <h3>Кількість квитків</h3>
        <div class = "quantity">
          <button type = "button" @click="decrease">-</button>
          <span>{{  count }}</span>
          <button type = "button" @click="increase">+</button>
        </div>
<!--        <div v-if="message" class = "confirm">-->
<!--          <h3>Бронюваня підтверджено</h3>-->
<!--          <p class = "message">{{ message }}</p>-->
<!--        </div>-->
<!--        <div v-else-if="tickets[selectedMovie][time] > 0">-->
<!--          <h3></h3>-->
<!--        </div>-->

        <p class = "total">До сплати {{  movies[selectedMovie].price * count }} грн.</p>
        <button class = "reserve" @click="reserve()">Забронювати</button>
        <p class = "message" role = "status">{{ message }}</p>
      </section>
    </article>

  </main>
</template>

<style scoped>
* {
  box-sizing: border-box;
}
body {
  margin: 0;
  background: #101522;
  color: #f4f5fa;
  font-family: Arial, sans-serif;
}
.status{
  padding: 10px;
  border-radius: 5px;
  font-weight: bold;
}
.sold {
  background: #492526;
  color: white;
}
.low{
  background: #493715;
  color: white;
}
.in-stock{
  background: #163b2c;
  color: white;
}
.cinema {
  max-width: 880px;
  padding: 24px;
  margin: 30px auto;
}
h1 {
  margin: 0;
  font-size: 36px;
  color: #fbbf24;
}
.subtitle {
  color: #aeb8ca;
}
.movie-buttons, .sessions, .quantity {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  align-items: center;
}
.movie-buttons {
  margin: 24px 0 16px;
}
.cinema-card {
  display: grid;
  grid-template-columns: 260px 1fr;
  gap: 24px;
  padding: 24px;
  background: #1c2435;
  border-radius: 16px;
  color: #aeb8ca;
}
.poster {
  width: 100%;
  aspect-ratio: 2 / 3;
  object-fit: cover;
  border-radius: 12px;
  background: #334155;
}
.details h2 {
  margin-top: 0;
}
.details h3 {
  font-size: 16px;
  margin: 22px 0 10px;
}
.price, .total {
  color: #fbbf24;
  font-weight: bold;
}
button {
  padding: 10px 15px;
  border: 1px solid #475569;
  border-radius: 8px;
  background: #303b51;
  color: white;
  font-size: 15px;
  cursor: pointer;
}
button:hover:not(:disabled) {
  background: #485873;
}
button[aria-pressed="true"], .reserve {
  background: #fbbf24;
  color: #101522;
  border-color: #fbbf24;
}
button[aria-pressed="true"]:hover, .reserve:hover {
  background: #fcd34d;
}
button:disabled {
  opacity: 0.35;
  cursor: not-allowed;
}
.quantity span {
  min-width: 32px;
  text-align: center;
  font-size: 20px;
  font-weight: bold;
}
.total {
  border-top: 1px solid #475569;
  padding-top: 18px;
  font-size: 23px;
}
.reserve {
  width: 100%;
  font-weight: bold;
}
.message {
  color: #86efac;
  min-height: 20px;
}
</style>