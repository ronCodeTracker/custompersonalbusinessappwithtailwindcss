






<script>
  let isOpen = false;
</script>

<nav class="bg-gray-800 text-white">
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex justify-between items-center h-16">
    <!-- Logo -->
    <div class="text-lg font-bold">MyApp</div>

    <!-- Hamburger Icon -->
    <button
      class="sm:hidden focus:outline-none"
      on:click={() => (isOpen = !isOpen)}
    >
      <svg
        class="w-6 h-6"
        xmlns="http://www.w3.org/2000/svg"
        fill="none"
        viewBox="0 0 24 24"
        stroke="currentColor"
      >
        <path
          stroke-linecap="round"
          stroke-linejoin="round"
          stroke-width="2"
          d={isOpen ? "M6 18L18 6M6 6l12 12" : "M4 6h16M4 12h16M4 18h16"}
        />
      </svg>
    </button>

    <!-- Links -->
    <div
      class={`${
        isOpen ? "block" : "hidden"
      } sm:flex sm:items-center sm:space-x-4`}
    >
      <a href="/" class="block px-3 py-2 rounded-md hover:bg-gray-700">Home</a>
      <a href="/about" class="block px-3 py-2 rounded-md hover:bg-gray-700">About</a>
      <a href="/contact" class="block px-3 py-2 rounded-md hover:bg-gray-700">Contact</a>
    </div>
  </div>
</nav>


<style>

 @import "tailwindcss";

</style>

















