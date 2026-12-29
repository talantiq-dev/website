<!-- A page of plain text, such as terms or help -->
<template>
  <div class="section-py">
    <div class="container">
      <div class="prose">
        <slot />
      </div>
    </div>
  </div>
</template>

<style scoped>
.prose { max-width: 65ch; margin: 0 auto; color: var(--color-neutral-800); line-height: 1.75; }
.prose :deep(h1) { font-size: 2.25rem; margin-bottom: 1rem; color: var(--color-neutral-900); font-weight: 700; }
.prose :deep(h2) { font-size: 1.5rem; margin: 2.25rem 0 0.75rem; color: var(--color-neutral-900); font-weight: 600; }
.prose :deep(p) { margin-bottom: 1.25rem; }
.prose :deep(ul) { margin-bottom: 1.25rem; padding-left: 1.625rem; list-style-type: disc; }
.prose :deep(li) { margin: 0.5rem 0; }
.prose :deep(a) { color: var(--color-primary-600); text-decoration: underline; }
.prose :deep(a:hover) { color: var(--color-primary-700); }
</style>
