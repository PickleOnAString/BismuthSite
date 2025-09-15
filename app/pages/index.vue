<style>
  h1 {
    margin-left: 0px;
    margin-right: 0px;
    text-align: center;
    margin-bottom: 0px;
  }
  h2 {
    margin-top: 0px;
  }
  h3 {
    margin-left: 0px;
    margin-right: 0px;
    margin-top: 0px;
    text-align: center;
  }
  p {
    margin-top: 5px;
    margin-bottom: 5px;
  }

  .container {
    margin-left: 0px;
    margin-right: 0px;
    background-color: #19191bda;
    border-radius: 15px;
    display: flex;
    flex-direction: row;
    padding: 50px;
    gap: 50px;
  }

  .container + .container {
    margin-top: 10px;
  }

  .bismuth-image {
    width: 450px;
    height: 450px;
    object-fit: scale-down;
  }

  .bismuth-text {
    display: flex;
    flex-direction: column;
    gap: 0px;
  }

  .bismuth-grow {
    flex-grow: 1;
  }

  .bismuth-button {
    background: linear-gradient(to right, #CE43EC, #752FFA);
    color: #ffffff;
    border: 0px;
    border-radius: 15px;
    width: 150px;
    height: 50px;
  }
  .bismuth-button:hover {
    background: linear-gradient(to right, #752FFA, #CE43EC);
  }
  .bismuth-button:active {
    background: linear-gradient(to right, #5c24c5, #8f2fa5);
  }
</style>

<template>
  <div>
    <NuxtRouteAnnouncer />
    <h1>Welcome to Bismuth</h1>
    <h3>Your mac, your rules.</h3>
    <div class="container">
      <img src="/bismuth_paper.png" alt="Bismuth" class="bismuth-image">
      <div class="bismuth-text">
        <h2>Bismuth paper. Spice up your desktop.</h2>
        <p>Create stunning desktop wallpapers from a single URL.</p>
        <p>BP lives in the menu bar, it will never get in your way.</p>
        <div class="bismuth-grow"/>
        <a href="/download#bismuth-paper">
          <button class="bismuth-button">Download</button>
        </a>
      </div>
    </div>
    <div class="container">
      <div class="bismuth-text bismuth-grow">
        <h2>Bismuth Icon. Theme your icons.</h2>
        <p>Effortlessly apply icons your applications.</p>
        <p>Includes extra utils for padding Icon Composer exports.</p>
        <div class="bismuth-grow"/>
        <a href="/download#bismuth-icon">
          <button class="bismuth-button">Download</button>
        </a>
      </div>
      <img src="/bismuth_icon.png" alt="Bismuth" class="bismuth-image">
    </div>
  </div>
</template>