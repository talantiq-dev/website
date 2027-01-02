<script setup lang="ts">
const config = useRuntimeConfig()
const { thingsTold } = useAppConfig()
const pageUrl = `${config.public.siteUrl}/thingstold`
const stores = [thingsTold.appStoreUrl, thingsTold.playStoreUrl].filter(Boolean)

const pages = [
  {
    title: 'Ask the person who knows',
    text: 'Talk, and the app records you. Or send a link to your mother, your uncle, your oldest cousin. They tell their story in the browser, with no app and no account, and it lands on the right page of your notebook.',
    image: 'app-ask',
    alt: 'Things Told asks: How would you like to tell it? Talk, write, or ask someone else',
  },
  {
    title: 'Hear it in their own voice',
    text: 'Everyone in the family gets a page: what they had, and everything they ever told about it. Press play, and there they are. If you allow it, recordings are written down too, and you can correct every word.',
    image: 'app-person',
    alt: 'The page of Grandma Ruth, with her quilt, a violin and two voice recordings',
  },
  {
    title: 'See whose hands it has been in',
    text: 'Write down who had it first, who kept it safe and who should have it one day. Only you see who it is meant for, until you decide to tell them.',
    image: 'app-family',
    alt: 'The family page, from great-grandparents down to you',
  },
]

const prices = [
  { name: 'Keeping', price: 'Free', text: 'Your notebook, photos, recordings, the family page, asking relatives, and a backup of everything.' },
  { name: 'One gift', price: 'Pay once', text: 'Wrap one heirloom or a whole collection for one person, with a card to print and labels with a code.' },
  { name: 'Lifetime', price: 'Pay once', text: 'Every gift from then on, and the family book with all photos and stories to print.' },
]

const faqs = [
  {
    q: 'Does the person who gets a gift need the app?',
    a: 'No. They tap the link or scan the card, and the gift opens in the browser of their phone, tablet or computer.',
  },
  {
    q: 'Do I need an account?',
    a: 'No. You can start right away. Sign in if you want to use your notebook on a second device, or to have it back after losing your phone.',
  },
  {
    q: 'Is it easy enough for my grandparents?',
    a: 'We made it with them in mind: large text, one clear button on each page, and recording instead of typing. To tell a story, they only need to tap the link you send and talk.',
  },
  {
    q: 'What does a gift cost?',
    a: 'The app shows the price in your currency before you buy. You can look inside the finished gift before you pay. There is no subscription.',
  },
  {
    q: 'What happens to our stories?',
    a: 'They belong to your family. We show no ads, do not track you and do not sell data. You can save everything in one file that opens without the app, and delete everything yourself.',
  },
  {
    q: 'Does an AI listen to our recordings?',
    a: 'Only if you say yes. Then Google’s AI writes them down, and does not learn from them. Without it, you keep the recording and can write the text yourself.',
  },
]

const giftIsOpen = ref(false)
const gift = useTemplateRef<HTMLElement>('gift')
async function openGift() {
  giftIsOpen.value = true
  await nextTick()
  gift.value?.focus({ preventScroll: true })
}

const title = 'Things Told: Family Heirlooms and the Stories Behind Them'
const description = 'Photograph what your family keeps, record the people who know its story, and give both as a gift. A notebook for heirlooms, for iPhone and Android.'
useSeoMeta({
  title,
  description,
  ogTitle: 'Every heirloom has a story',
  ogDescription: description,
  ogImage: `${config.public.siteUrl}/thingstold/img/og.jpg`,
  ogUrl: pageUrl,
  twitterCard: 'summary_large_image',
})

useHead({
  link: [
    { rel: 'canonical', href: pageUrl },
    { rel: 'apple-touch-icon', href: '/thingstold/img/icon.png', key: 'touch-icon' },
    { rel: 'stylesheet', href: 'https://fonts.googleapis.com/css2?family=Caveat:wght@600&family=Playfair+Display:wght@600;700&display=swap' },
  ],
  script: [
    {
      type: 'application/ld+json',
      innerHTML: JSON.stringify([
        ...(stores.length
          ? [{
              '@context': 'https://schema.org',
              '@type': 'MobileApplication',
              'name': 'Things Told',
              'operatingSystem': [thingsTold.appStoreUrl && 'iOS', thingsTold.playStoreUrl && 'Android'].filter(Boolean).join(', '),
              'applicationCategory': 'LifestyleApplication',
              'url': pageUrl,
              'image': `${config.public.siteUrl}/thingstold/img/icon.png`,
              'installUrl': stores,
              'offers': { '@type': 'Offer', 'price': '0', 'priceCurrency': 'USD' },
              'publisher': { '@type': 'Organization', 'name': 'Talentiq Solutions', 'url': config.public.siteUrl },
            }]
          : []),
        {
          '@context': 'https://schema.org',
          '@type': 'FAQPage',
          'mainEntity': faqs.map(f => ({ '@type': 'Question', 'name': f.q, 'acceptedAnswer': { '@type': 'Answer', 'text': f.a } })),
        },
      ]),
    },
  ],
})
</script>

<template>
  <div class="notebook">
    <section class="opening">
      <div class="container opening-grid">
        <div>
          <h1>Every heirloom has a story. Keep the two together.</h1>
          <p class="lead">
            Things Told is a notebook for what your family keeps. Photograph the violin, record the person who remembers the songs, and one day give both to someone who will look after them.
          </p>
          <ThingsToldStores />
        </div>

        <div class="taped">
          <figure class="print watch">
            <img src="/thingstold/img/watch.webp" alt="A gold pocket watch with its chain" width="640" height="480">
          </figure>
          <figure class="print quilt">
            <img src="/thingstold/img/quilt.webp" alt="A patchwork quilt in red and cream" width="640" height="480">
          </figure>
          <figure class="print violin">
            <img src="/thingstold/img/violin.webp" alt="An old violin and its bow on a lace doily" width="1100" height="733">
            <figcaption>He only knew five songs.</figcaption>
          </figure>
        </div>
      </div>
    </section>

    <section class="container first-page">
      <div class="device">
        <img src="/thingstold/img/app-violin.webp" alt="The page of Henry’s violin in Things Told, with a photo, a recording by Grandma Ruth and a memory from Dad" width="640" height="1314" loading="lazy">
      </div>
      <div>
        <h2>A page for everything you keep</h2>
        <p>
          A watch, a skillet, a box of letters. Each gets a page of its own, with photos, where it came from, and the stories people tell about it. You turn the pages like in a real notebook.
        </p>
        <p class="hand">
          “He let me hold the bow once, when I was six. I did not dare to breathe.”
        </p>
      </div>
    </section>

    <section class="container spreads">
      <article v-for="item in pages" :key="item.image">
        <div class="device" :class="item.image">
          <img :src="`/thingstold/img/${item.image}.webp`" :alt="item.alt" width="640" height="1314" loading="lazy">
        </div>
        <h2>{{ item.title }}</h2>
        <p>{{ item.text }}</p>
      </article>
    </section>

    <section class="giving">
      <div class="container giving-grid">
        <div>
          <h2>Then give it, story and all</h2>
          <p>
            Wrap an heirloom’s story for one person: choose the look, write a few words, and set the day it may be opened. They unwrap it on their phone and hear the voices behind it.
          </p>
          <p>
            They can also print a label with a code for the heirloom itself. Years from now, someone scans it and the story opens again.
          </p>
        </div>

        <div class="table">
          <div v-if="!giftIsOpen" class="wrapped">
            <p class="for">
              For Emma
            </p>
            <button type="button" class="parcel" aria-label="Open the sample gift" @click="openGift">
                <svg viewBox="0 0 240 210" aria-hidden="true">
                <path d="M16 58 L224 54 L227 200 L13 203 Z" fill="#B48C5A"/>
                <path d="M16 58 L224 54 L225 92 L15 95 Z" fill="#C39C69"/>
                <path d="M13 203 L62 130 L15 95 M227 200 L180 128 L225 92 M62 130 L180 128" stroke="#8F6A3E" stroke-width="1.6" fill="none" opacity="0.7"/>
                <path d="M40 57 L52 201 M150 56 L160 200 M200 60 L190 120" stroke="#D2AF7E" stroke-width="1.2" fill="none" opacity="0.6"/>
                <g class="string">
                <path d="M118 55 L120 202 M14 130 L226 127" stroke="#6E5233" stroke-width="6.5" fill="none"/>
                <path d="M118 55 L120 202 M14 130 L226 127" stroke="#E6D4AE" stroke-width="4" stroke-dasharray="5 2.5" fill="none"/>
                <path d="M119 128 C84 78 44 88 60 110 C72 126 102 128 119 128 C154 78 196 86 180 108 C168 124 138 128 119 128 C108 146 92 158 78 160 M119 128 C130 148 146 160 162 158" stroke="#6E5233" stroke-width="6" fill="none" stroke-linecap="round"/>
                <path d="M119 128 C84 78 44 88 60 110 C72 126 102 128 119 128 C154 78 196 86 180 108 C168 124 138 128 119 128 C108 146 92 158 78 160 M119 128 C130 148 146 160 162 158" stroke="#E6D4AE" stroke-width="3.6" fill="none" stroke-linecap="round" stroke-dasharray="5 2.5"/>
                <path d="M119 103 C130 101 142 108 143 118 C149 128 144 142 134 147 C126 155 112 154 105 147 C94 142 91 129 96 119 C98 108 108 102 119 103 Z" fill="#7E2A26"/>
                <circle cx="119.500" cy="128" r="16.500" fill="none" stroke="#A44A40" stroke-width="2.4"/>
                <path d="M119.500 137 C108 129 111 119 119.500 124 C128 119 131 129 119.500 137 Z" fill="#A44A40"/>
                </g>
                </svg>
            </button>
            <button type="button" class="open" @click="openGift">
              Open the sample gift
            </button>
          </div>
          <div v-else ref="gift" class="unwrapped" tabindex="-1">
            <p class="words">
              It has been waiting for you. Five songs are enough.
            </p>
            <p class="from">
              Dad
            </p>
            <div class="album">
              <img src="/thingstold/img/violin.webp" alt="An old violin and its bow on a lace doily" width="1100" height="733">
            </div>
            <p class="caption">
              On Rose’s lace, where it belongs
            </p>
          </div>
        </div>
      </div>
    </section>

    <section class="container prices">
      <h2>Keeping is free. You pay when you give.</h2>
      <dl>
        <div v-for="item in prices" :key="item.name">
          <dt>{{ item.name }} <span>{{ item.price }}</span></dt>
          <dd>{{ item.text }}</dd>
        </div>
      </dl>
    </section>

    <section class="container questions">
      <h2>Questions</h2>
      <details v-for="faq in faqs" :key="faq.q">
        <summary>{{ faq.q }}</summary>
        <p>{{ faq.a }}</p>
      </details>
      <p class="more">
        More answers are on the <NuxtLink to="/thingstold/help">help page</NuxtLink>. Read our <NuxtLink to="/thingstold/privacy">privacy policy</NuxtLink> and <NuxtLink to="/thingstold/terms">terms</NuxtLink>.
      </p>
    </section>

    <section class="cover">
      <div class="stitched">
        <img src="/thingstold/img/letter.webp" alt="" width="132" height="132" loading="lazy">
        <h2>Ask while they can still tell you</h2>
        <ThingsToldStores />
      </div>
    </section>
  </div>
</template>

<style scoped>
.notebook {
  --ink: #22201e;
  --soft: #5b544c;
  --pine: #1f4a36;
  --brass: #b0713a;
  --serif: 'Playfair Display', Georgia, serif;
  --hand: 'Caveat', 'Segoe Script', cursive;
  background: #f9f2e4 url('/thingstold/img/paper.webp') top center / 1220px auto;
  color: var(--ink);
  font-size: 1.1875rem;
  line-height: 1.65;
  overflow-x: clip;
}

h1,
h2 {
  font-family: var(--serif);
  font-weight: 700;
  line-height: 1.15;
  letter-spacing: -0.01em;
  text-wrap: balance;
}

h1 { font-size: clamp(2.5rem, 5.2vw, 4.25rem); }
h2 { font-size: clamp(1.875rem, 3.4vw, 2.75rem); }
p { text-wrap: pretty; }

.lead {
  max-width: 34rem;
  margin: 1.5rem 0 2.25rem;
  font-size: 1.3125rem;
  color: var(--soft);
}

.opening { padding: clamp(3rem, 7vw, 6rem) 0; }
.opening-grid { display: grid; gap: 4rem; align-items: center; }

/* Photos taped to the page */
.taped { position: relative; max-width: 560px; width: 100%; margin: 0 auto; padding: 24% 0 20%; }

.print {
  position: relative;
  padding: 2.2%;
  background: #fffdf8;
  box-shadow: 0 1px 2px rgba(60, 40, 20, 0.25), 0 14px 28px -10px rgba(60, 40, 20, 0.4);
}

.print::before {
  content: '';
  position: absolute;
  top: -1.1rem;
  left: 50%;
  width: 6.5rem;
  height: 2rem;
  background: url('/thingstold/img/tape.webp') center / 100% 100%;
  transform: translateX(-50%) rotate(-1.5deg);
}

.print img { display: block; width: 100%; height: auto; }
.violin { z-index: 1; transform: rotate(-1.6deg); }

.violin figcaption {
  padding: 0.5rem 0 0.25rem;
  font-family: var(--hand);
  font-size: clamp(1.75rem, 4.6vw, 2.5rem);
  line-height: 1.15;
  text-align: center;
  color: var(--pine);
}

.watch,
.quilt { position: absolute; width: 46%; }
.watch { top: 0; right: 0; transform: rotate(4deg); }
.quilt { bottom: 0; left: 0; transform: rotate(-5deg); }

/* A plain phone around the real app */
.device {
  width: 100%;
  max-width: 300px;
  margin: 0 auto;
  padding: 8px;
  border-radius: 38px;
  background: #17130f;
  box-shadow: 0 0 0 1px #8c7a5e, 0 24px 44px -18px rgba(60, 40, 20, 0.55);
}

.device img { display: block; width: 100%; height: auto; border-radius: 30px; }

.first-page { display: grid; gap: 3rem; align-items: center; padding-top: 2rem; padding-bottom: clamp(3rem, 7vw, 6rem); }
.first-page h2 { margin-bottom: 1.25rem; }
.first-page p { max-width: 34rem; }

.first-page .hand {
  margin-top: 2rem;
  font-family: var(--hand);
  font-size: clamp(1.75rem, 3.4vw, 2.375rem);
  line-height: 1.25;
  color: var(--pine);
}

.spreads { display: grid; gap: 4rem 3rem; padding-bottom: clamp(4rem, 9vw, 7.5rem); }
.spreads h2 { margin: 2rem 0 0.75rem; font-size: 1.75rem; }

/* The gift, on the dark pages of an album */
.giving { background: #2a2521; color: #f1e8d6; padding: clamp(4rem, 8vw, 7rem) 0; }
.giving-grid { display: grid; gap: 3.5rem; align-items: center; }
.giving h2 { margin-bottom: 1.5rem; }
.giving-grid > div > p { max-width: 33rem; margin-bottom: 1.25rem; color: #d6cab5; }
.table { min-height: 30rem; display: grid; place-items: center; text-align: center; }
.wrapped { display: flex; flex-direction: column; align-items: center; gap: 1.5rem; }
.for { font-family: var(--serif); font-size: 2.125rem; font-weight: 700; }
.parcel { width: 250px; padding: 0; border: 0; background: none; cursor: pointer; transition: transform 0.25s ease; }
.parcel:hover { transform: rotate(-1.5deg) scale(1.03); }
.parcel svg { display: block; width: 100%; overflow: visible; }

.open {
  min-height: 3.625rem;
  padding: 0.75rem 2rem;
  border: 0;
  border-radius: 4px;
  background: #eadcbd;
  color: #2a2521;
  font: 600 1.1875rem var(--font-sans);
  cursor: pointer;
}

.parcel:focus-visible,
.open:focus-visible { outline: 3px solid #e0ae8e; outline-offset: 4px; }
.unwrapped { width: 100%; max-width: 500px; }
.unwrapped:focus { outline: none; }
.words { font-family: var(--serif); font-size: 1.625rem; line-height: 1.4; }
.from { margin: 0.5rem 0 2rem; color: #c3b69f; }

.album { position: relative; padding: 12px; background: #f6efdf; box-shadow: 0 6px 18px rgba(0, 0, 0, 0.5); transform: rotate(-1.2deg); }
.album img { display: block; width: 100%; height: auto; }

.album::before,
.album::after {
  content: '';
  position: absolute;
  left: -6px;
  right: -6px;
  height: 38px;
  background:
    linear-gradient(135deg, #171310 50%, transparent 50.5%) left / 38px 38px no-repeat,
    linear-gradient(225deg, #171310 50%, transparent 50.5%) right / 38px 38px no-repeat;
}

.album::before { top: -6px; }
.album::after { bottom: -6px; transform: scaleY(-1); }
.caption { margin-top: 1.5rem; font-family: var(--hand); font-size: 1.875rem; }

@media (prefers-reduced-motion: no-preference) {
  .unwrapped > * { animation: appear 0.7s ease both; }
  .unwrapped > .album { animation: put-down 0.8s 0.35s ease both; }
  .unwrapped > .caption { animation-delay: 0.9s; }
}

@keyframes appear { from { opacity: 0; } }
@keyframes put-down { from { opacity: 0; transform: translateY(24px) rotate(2deg); } }

.prices { padding-top: clamp(4rem, 9vw, 7rem); padding-bottom: clamp(3rem, 6vw, 5rem); }
.prices dl { margin-top: 2.5rem; border-top: 1px solid #cdbf9f; }
.prices dl > div { display: grid; gap: 0.25rem 2rem; padding: 1.5rem 0; border-bottom: 1px solid #cdbf9f; }
.prices dt { display: flex; justify-content: space-between; gap: 1rem; font-family: var(--serif); font-size: 1.5rem; font-weight: 700; }
.prices dt span { font-family: var(--hand); font-size: 1.75rem; font-weight: 600; color: var(--pine); }
.prices dd { color: var(--soft); }

.questions > * { max-width: 820px; }
.questions { padding-bottom: clamp(4rem, 9vw, 7rem); }
.questions h2 { margin-bottom: 1rem; }
.questions details { border-bottom: 1px solid #cdbf9f; }
.questions summary { padding: 1.25rem 0; font-weight: 600; cursor: pointer; }
.questions summary:focus-visible { outline: 3px solid var(--brass); outline-offset: 2px; }
.questions details p { padding-bottom: 1.5rem; color: var(--soft); }
.more { margin-top: 2rem; }
.more a { color: var(--pine); font-weight: 600; text-decoration: underline; text-underline-offset: 4px; }

/* The closed notebook at the end */
.cover { background: #264231 url('/thingstold/img/leather.webp') center / 320px; padding: clamp(1rem, 2.5vw, 2rem); }

.stitched {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.75rem;
  padding: clamp(3.5rem, 8vw, 6rem) 1.25rem;
  border: 2px dashed #ddb273;
  border-radius: 16px;
  text-align: center;
  color: #f3dcb4;
}

.stitched :deep(.stores) { justify-content: center; }

.stitched :deep(.store) {
  padding: 0.75rem 2rem;
  border-radius: 4px;
  background: #ddb273;
  color: #22301f;
}

/* On a phone the part that matters is enough */
@media (max-width: 759px) {
  .spreads .device { padding-bottom: 0; border-radius: 38px 38px 0 0; clip-path: inset(-20px -20px 0); }
  .spreads .device img { aspect-ratio: 640 / 900; object-fit: cover; object-position: top; border-radius: 30px 30px 0 0; }
  .spreads .device.app-ask img { object-position: 0 88%; }
}

@media (min-width: 760px) {
  .spreads { grid-template-columns: repeat(3, 1fr); }
  .prices dl > div { grid-template-columns: 20rem 1fr; align-items: baseline; }
}

@media (min-width: 960px) {
  .opening-grid { grid-template-columns: 1.05fr 1fr; }
  .first-page { grid-template-columns: 1fr 1.25fr; }
  .giving-grid { grid-template-columns: 1fr 1.05fr; }
}
</style>
