<template>
  <div>
    <h1>Island without function prop (control)</h1>
    <!-- This works fine because all props are JSON-serializable -->
    <MyList :items="[1, 2, 3]" />
  </div>
</template>
