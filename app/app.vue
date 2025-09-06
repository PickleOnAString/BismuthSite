<style>
  @import url('https://fonts.googleapis.com/css2?family=Outfit:wght@100..900&display=swap');
  
  body {
    font-family: "Outfit", sans-serif;
    margin: 0;
    padding: 0;
    background-color: #0b0b0c;
    color: #ffffff;
    padding: 10px;
  }

  .padding {
    height: 50px;
  }

  .navContainer {
    height: 50px;
    margin-top: 10px;
    margin-left: 10px;
    margin-right: 10px;
    display: flex;
    align-items: center;
    border-radius: 15px;
    padding-left: 10px;
    background-color: #19191bda;
    backdrop-filter: blur(10px);
    gap: 10px;
  }

  .pinned-div {
        position: fixed;
        top: 0; /* Positions the div at the very top of the viewport */
        left: 0; /* Aligns the div to the left edge of the viewport */
        width: 100%; /* Ensures the div spans the full width of the viewport */
        z-index: 100; /* Optional: Ensures the div appears above other content */
  }
</style>

<template>
  <div>
    <NuxtRouteAnnouncer />
    <div class="padding"/>
    <div class="pinned-div">
      <div class="navContainer">
        <NuxtLink to="/">Home</NuxtLink>
        <NuxtLink to="/download">Download</NuxtLink>
      </div>
    </div>
    <NuxtPage />
  </div>
</template>