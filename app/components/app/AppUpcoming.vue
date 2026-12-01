<template>
<section class="app-upcoming">
    <div class="app-upcoming__wrapper">
        <div class="app-upcoming__container">
            <h2 class="app-upcoming__title section-title">Мероприятия</h2>
            

             <TheSwiper :component="EventCard" :list="list" class="app-upcoming__swiper" />

            <a href="#" class="app-upcoming__link link">Смотреть все</a>
        </div>
    </div>
</section>
</template>

<script setup>
// Убрали ручной импорт EventCard, Nuxt сам его найдет
const list = ref([]);
const config = useRuntimeConfig();

// Формируем путь с учетом baseURL (/nuxt-lenny-art/)
const base = config.app.baseURL || '/';
// Убираем возможные двойные слэши
const jsonUrl = `${base}json/events.json`.replace(/([^:]\/)\/+/g, "$1");

const { data } = await useAsyncData('upcoming-events', () => {
  return $fetch(jsonUrl);
});

if (data.value) {
  list.value = data.value;
}
</script>

<style lang="less">
.app-upcoming {
    position: relative;
    width: 100%;
    padding: 35px 0 40px;
    overflow: hidden;
    @media @bw1340 {
        padding: 25px 0 35px;
    }
    &::before,
    &::after {
        content: "";
        display: block;
        position: absolute;
        top: 0;
        width: 0;
        height: 0;
        border-bottom: 35px solid fade(@white, 60%);
        @media @bw1340 {
            border-bottom: 25px solid fade(@white, 60%);
        }
    }
    &::before {
        left: 0;
        border-right: 34vw solid transparent;
    }
    &::after {
        right: 0;
        border-left: 66vw solid transparent;
    }
    &__wrapper {
        width: 100%;
        padding: 90px 0 70px;
        background-color: fade(@white, 60%);
        @media @bw1660 {
            padding: 70px 0 55px;
        }
        @media @bw1340 {
            padding: 60px 0 40px;
        }
        @media @bw768 {
            padding: 30px 0 40px;
        }
        &::before,
        &::after {
            content: "";
            display: block;
            width: 0;
            height: 0;
            position: absolute; 
            bottom: 0;
            border-top: 40px solid fade(@white, 60%);
            @media @bw1340 {
                border-top: 35px solid fade(@white, 60%);
            } 
        }
        &::before {
            left: 0;
            border-right: 61vw solid transparent;
        }
        &::after {
            right: 0;
            border-left: 39vw solid transparent;
        }
    }
    &__container {
        .container();
        display: flex;
        flex-direction: column;
    }
    &__link {
        margin-top: 15px;
        margin-left: auto;
        @media @bw768 {
            margin-top: 30px;
        }
    }
}
</style>