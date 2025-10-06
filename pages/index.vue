<template>
  <div class="min-h-screen bg-white">
    <section class="relative w-full bg-brand-yellow pt-4 pb-2 md:pt-6 md:pb-3">
      <div class="container mx-auto px-4">
        <div class="flex justify-center items-center">
          <img
            src="https://i.postimg.cc/nhN43Wb5/a3cb18348073b13987e35cca1bef7475-1-1-1.png"
            alt="Divine Light"
            class="w-full max-w-[650px] md:max-w-[900px] lg:max-w-[1000px] h-auto object-contain mx-auto"
          />
        </div>
      </div>
    </section>

    <section class="pt-2 pb-2 md:pt-3 md:pb-3 lg:pt-4 lg:pb-4">
      <div class="container mx-auto px-4">
        <div class="text-center mb-4 md:mb-5 lg:mb-6">
          <h1 class="text-2xl md:text-4xl lg:text-5xl font-bold mb-2 md:mb-3 lg:mb-4 leading-tight px-4">
            Расскажите друзьям о нашем магазине<br class="hidden sm:block" />
            и получите скидку 15% на следующий заказ!
          </h1>
          <p class="text-lg md:text-xl lg:text-2xl text-gray-700">
            Три простых шага для получения подарка
          </p>
        </div>

        <div class="relative max-w-6xl mx-auto mb-4 md:mb-6 lg:mb-8">
          <svg
            class="hidden lg:block absolute top-1/2 left-0 w-full h-24 -translate-y-1/2 pointer-events-none"
            viewBox="0 0 1000 100"
            preserveAspectRatio="none"
          >
            <path
              d="M 200 50 Q 350 20, 500 50 T 800 50"
              stroke="#FFE500"
              stroke-width="2"
              fill="none"
              stroke-dasharray="8,8"
            />
            <circle cx="210" cy="50" r="6" fill="#FFE500" />
            <circle cx="490" cy="50" r="6" fill="#FFE500" />
            <circle cx="790" cy="50" r="6" fill="#FFE500" />
            <path d="M 790 50 L 775 45 L 775 55 Z" fill="#FFE500" />
          </svg>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-6 md:gap-4 lg:gap-6 items-center relative z-10">
            <div class="flex justify-center animate-fade-in" style="animation-delay: 0.1s">
              <StepCard number="01">
                Расскажите друзьям<br />
                о Divine Light,<br />
                поделившись<br />
                ссылкой ниже
              </StepCard>
            </div>

            <div class="flex justify-center animate-fade-in" style="animation-delay: 0.3s">
              <StepCard number="02">
                Друзья узнают об<br />
                акции по Вашей<br />
                ссылке и совершат<br />
                покупку на нашем<br />
                сайте
              </StepCard>
            </div>

            <div class="flex justify-center animate-fade-in" style="animation-delay: 0.5s">
              <StepCard number="03">
                После покупки<br />
                друга Вы получите<br />
                купон на -15% на<br />
                следующую<br />
                покупку
              </StepCard>
            </div>
          </div>
        </div>

        <div class="flex justify-center px-4">
          <button
            class="bg-brand-yellow hover:bg-yellow-400 transition-colors px-12 md:px-16 py-3 md:py-4 text-base md:text-lg lg:text-xl font-medium uppercase tracking-wide w-full max-w-md md:w-auto"
          >
            ПОДЕЛИТЬСЯ
          </button>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
</script>
