<script setup lang="ts">
useHead({ title: 'Privacy · Things Told by Talentiq' })
</script>

<template>
  <ProsePage>
    <h1>Privacy in Things Told</h1>
    <p>Things Told keeps family memories. They belong to the family, not to us. This page says what we keep, why, where, and how to have it deleted.</p>
    <p>It covers the Things Told app and the pages under talantiq.com/thingstold. They are made by Talentiq Solutions Inc. ("we"). Our other app, Sapid, has <NuxtLink to="/privacy">its own privacy policy</NuxtLink>.</p>

    <h2>In short</h2>
    <ul>
      <li>We do not sell data, show ads or track you, and the app contains no analytics tools.</li>
      <li>We do not ask for your location, and remove it from the photos you add.</li>
      <li>What you save is shown only to you and to people who have a link you made.</li>
      <li>You can delete everything yourself, in the app.</li>
    </ul>

    <h2>What you save</h2>
    <p>We store what you put in your vault: photos, voice recordings, written stories, and details of an heirloom such as its age, its origin, where it is kept, who owned it and who should have it one day. This can include the names of other people. We also store the gifts and links you make, with the names and the message on them.</p>
    <p>When you share an heirloom, others never see where it is kept or who you have meant it for.</p>

    <h2>Writing recordings down</h2>
    <p>If you allow it, Google's AI (Gemini on Google Cloud) listens to recordings and writes them down, and suggests questions to ask. For this it receives the recording, the name of the person speaking and what you noted about the heirloom. It works in the United States, on our behalf, and Google does not use any of it to train its AI.</p>
    <p>The app asks you first. You can change your answer at any time under "Print &amp; save". It also covers recordings that arrive through links you send while it is switched on. The pages for relatives say so before they record, and they can write their story instead.</p>

    <h2>Your vault and your account</h2>
    <p>You can use the app without an account. Your vault then belongs to a random number stored on your phone. On an Android phone it is a number that Android gives the app.</p>
    <p>If you sign in, we also keep your email address, and your name if Apple or Google passes it on. Our provider Clerk runs the sign-in. There are no passwords.</p>

    <h2>When a relative adds a story</h2>
    <p>If someone sent you a link, what you add there (your name, how you are related, your words, your voice, your photo) goes into the vault of the person who sent it. They can keep it, pass it on in a gift, or delete it. Ask them if you want something removed, or write to us.</p>

    <h2>When you open a gift</h2>
    <p>The person who gave it can see when it was first opened, and reads the thank-you if you send one.</p>

    <h2>Purchases</h2>
    <p>Apple or Google handles the payment. We never see your card. Our provider RevenueCat tells us what was bought, under a random number that does not contain your name.</p>

    <h2>Alerts</h2>
    <p>If you turn alerts on, we store an address for your phone and send alerts through Expo and Apple or Google. An alert contains names and the title of an heirloom, never the story itself.</p>

    <h2>Technical records</h2>
    <p>Our server records each request for 30 days: the time, the internet address (IP), the type of device or browser, and the address that was opened. We use this to fix faults and stop misuse. GitHub, which hosts the pages on talantiq.com, keeps similar records.</p>

    <h2>Who works for us</h2>
    <p>These companies process data for us, each only for its part:</p>
    <ul>
      <li><a href="https://cloud.google.com/terms/cloud-privacy-notice" target="_blank" rel="noopener">Google Cloud</a>: our server, database, files and the AI that writes recordings down, in the United States</li>
      <li><a href="https://clerk.com/legal/privacy" target="_blank" rel="noopener">Clerk</a>: sign-in</li>
      <li><a href="https://www.revenuecat.com/privacy" target="_blank" rel="noopener">RevenueCat</a>: purchases</li>
      <li><a href="https://expo.dev/privacy" target="_blank" rel="noopener">Expo</a>: alerts</li>
      <li><a href="https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement" target="_blank" rel="noopener">GitHub</a>: the pages on talantiq.com</li>
    </ul>
    <p>We pass data to no one else unless the law requires it.</p>

    <h2>Links are keys</h2>
    <p>Anyone who has a gift link, a family link or a printed code can open it, without signing in. Share them only with people you trust. You can switch off a link or withdraw a gift in the app at any time.</p>

    <h2>How long we keep it, and how to delete it</h2>
    <ul>
      <li>We keep your vault until you delete it. Deleting the app from your phone does not delete the vault.</li>
      <li>You can delete single stories, photos and heirlooms in the app.</li>
      <li>To delete everything, open "Print &amp; save" and tap "Delete everything". If you are signed in, tap "Manage account", then "Delete account".</li>
      <li>After "Delete everything" without an account, one random number stays with us, so that you do not lose what you paid for.</li>
      <li>Deleted data stays in our backups for up to 30 days. Then it is gone for good.</li>
    </ul>

    <h2>Why we may do this</h2>
    <p>We process your data to provide what you asked for, which is our contract with you (Art. 6(1)(b) GDPR). We keep technical records and protect the service because we have a legitimate interest in running it safely (Art. 6(1)(f) GDPR). Alerts, and writing recordings down with AI, need your consent, which you can withdraw in the app at any time (Art. 6(1)(a) GDPR).</p>

    <h2>Your rights</h2>
    <p>You can ask us what we store about you, and have it corrected, deleted, handed over or no longer used. A copy of your vault is always available in the app under "Backup of everything". You can also complain to the data protection authority where you live.</p>

    <h2>Children</h2>
    <p>The app is for adults and is not meant for children under 13. Families may save photos and stories about their children. Please decide with care what you share.</p>

    <h2>Security</h2>
    <p>Data is encrypted on its way and in storage. Files are not public, and every vault is kept apart from the others. No system is perfect, so keep a backup of what matters to you.</p>

    <h2>Changes</h2>
    <p>If we change something important, we say so in the app before it applies. This version is from 28 December 2026.</p>

    <h2>Contact</h2>
    <p>Talentiq Solutions Inc., <SupportContact /></p>
  </ProsePage>
</template>
