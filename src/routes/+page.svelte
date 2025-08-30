

<script>
     import RonsWeb from '$lib/assets/RonsWeb.gif';
     import RonsWeb2 from '$lib/assets/skate02.gif';
    
     import Navbar from '$lib/Navbar.svelte';
       



    // This is the root page of your app. You can delete it and create your own.
    let count = $state(0);

    function increment() {
        count += 1;
    }
</script>



<!--
<h1>Welcome to SvelteKit</h1>
<p>Visit <a href="https://svelte.dev/docs/kit">svelte.dev/docs/kit</a> to read the documentation</p>
<div class="text-3xl">count is: {count}</div>
<button onclick={increment} class="Pad01 bg-purple-500 text-white font-bold py-2 px-4 rounded">Increment</button>     
<div>count is: {count}</div>
   
      <h1 class="text-3xl font-bold underline">
    Hello world!
  </h1>

<img src={RonsWeb} alt="RonsWeb" />

-->


<div class="bodyCentral"></div>

<div
 class="heading" 
 style="background-image: url({RonsWeb});"
  ></div>







<Navbar />
<slot />




<style>

    @import "tailwindcss";



    .Pad01 {
        padding: 10px;
    }

    .heading {    
        height: 170px; /* Adjust as needed */
        width: 100%; /* Full width */
        background-color: #0000CC;
        
        background-size:contain;
        background-position: center;
        background-repeat: no-repeat;
        
         /*margin: 0px;*/
        margin-right: 20px;
        margin-bottom: 10px;
        


     }

     .bodyCentral {
          background-color: lightgray;
      }



</style>


