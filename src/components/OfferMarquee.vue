<template>
  <div class="offer-marquee" role="region" aria-label="Jewellery offers">
    <div class="offer-marquee__track">
      <div class="offer-marquee__group">
        <span>Enjoy special discount pricing on jewellery purchased upfront</span>
        <span class="offer-marquee__separator" aria-hidden="true">✦</span>
        <span>Get pierced with a decorative top and receive a complimentary downsize</span>
        <span class="offer-marquee__separator" aria-hidden="true">✦</span>
        <span>
          Get one complimentary downsize when you book another piercing appointment session within
          12–15 weeks of your previous piercing appointment session.
        </span>
        <span class="offer-marquee__separator" aria-hidden="true">✦</span>
        <span>Offers apply to select piercings only</span>
      </div>
      <div class="offer-marquee__group" aria-hidden="true">
        <span>Enjoy special discount pricing on jewellery purchased upfront</span>
        <span class="offer-marquee__separator">✦</span>
        <span>Get pierced with a decorative top and receive a complimentary downsize</span>
        <span class="offer-marquee__separator">✦</span>
        <span>
          Get one complimentary downsize when you book another piercing appointment session within
          12–15 weeks of your previous piercing appointment session.
        </span>
        <span class="offer-marquee__separator">✦</span>
        <span>Offers apply to select piercings only</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.offer-marquee {
  position: relative;
  z-index: 2;
  display: flex;
  width: 100%;
  height: 40px;
  box-sizing: border-box;
  align-items: center;
  overflow: hidden;
  padding: 0;
  background: #837694;
  color: #fff;
  font-size: 0.875rem;
  font-weight: 500;
}

.offer-marquee__track {
  display: flex;
  align-items: center;
  width: max-content;
  animation: offer-marquee-scroll 32s linear infinite;
}

.offer-marquee__group {
  display: flex;
  flex: 0 0 max-content;
  align-items: center;
  justify-content: space-around;
  width: max-content;
  min-width: 100vw;
  gap: clamp(1.5rem, 4vw, 4rem);
  padding: 0 1.5rem;
  white-space: nowrap;
}

.offer-marquee__separator {
  color: #e7d8f6;
}

.offer-marquee:hover .offer-marquee__track {
  animation-play-state: paused;
}

@keyframes offer-marquee-scroll {
  to {
    transform: translateX(-50%);
  }
}

@media (prefers-reduced-motion: reduce) {
  .offer-marquee__track {
    width: 100%;
    animation: none;
  }

  .offer-marquee__group {
    width: 100%;
    min-width: 0;
    flex-wrap: wrap;
    justify-content: center;
    gap: 0.5rem 1rem;
    white-space: normal;
    text-align: center;
  }

  .offer-marquee__group[aria-hidden='true'] {
    display: none;
  }
}
</style>
