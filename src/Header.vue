<script setup lang="ts"></script>

<template>
  <div class="wrapper">
    <header class="header">
      <div class="header__body">
        <div class="header__logo">
          <img src="../public/assets/icons/logo.svg" alt="logo" />
        </div>
        <ul class="header__list">
          <li class="header__list-item">
            <a href="/">DISCOVER</a>
          </li>
          <li class="header__list-item">
            <a href="/">CREATORS</a>
          </li>
          <li class="header__list-item">
            <a href="/">SELL</a>
          </li>
          <li class="header__list-item">
            <a href="/">STATS</a>
          </li>
        </ul>
        <form class="header__form">
          <div class="header__search">
            <img src="../public/assets/icons/search.svg" alt="search" />
            <input
              class="header__search-input"
              type="text"
              placeholder="Search Art Work / Creator"
            />
          </div>
        </form>
        <button class="header__button">CONNECT WALLET</button>
      </div>
    </header>
  </div>
</template>

<style scoped>

.header {
  width: 100%;
  padding: 45px 96px 45px 93px;
}

.header__body {
  width: 100%;
  display: flex;
  flex-direction: row;
  justify-content: space-between;
}

.header__logo {
}

.header__list {
  display: flex;
  flex-direction: row;
  align-items: center;
  color: #606060;
  gap: 53px;
}

.header__list-item {
}

.header__form {
}

.header__search {
}

.header__search-input {
}

.header__button {
}
</style>
