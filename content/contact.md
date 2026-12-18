---
title: Contact
type: page
share: false
reading_time: false
show_date: false
---

<div class="grid grid-cols-1 md:grid-cols-2 gap-8 items-start my-8">
<div>
<p class="text-lg leading-relaxed text-gray-700 dark:text-gray-300">
Do you need help digitising your processes? Do you have questions about
containers and how you can use this technology profitably and securely
in your environment? Then get in touch with us. We will find a solution
for your needs.</p>
<p>
katalytic IT<br/>
Nedergaden 18<br/>
6470 Sydals, Denmark<br/>
<br/>
VAT number: DK-43313002
</p>
</div>
<div class="flex justify-center">
<img src="https://x.x68k.de/img/dansk-postkasse.jpg?src=kit.com" alt="Danish mailbox" class="rounded-xl shadow-lg max-h-[380px] w-full object-cover">
</div>
</div>

<div class="w-full my-10">

<h2 class="text-2xl font-bold mb-6">Send us a message</h2>

<form action="https://formspree.io/f/xljnwgnq" method="POST" class="space-y-4">

<div id="form-status" class="mt-4 hidden p-4 rounded-lg"></div>

<script>
const form = document.querySelector('form[action*="formspree.io"]');
const status = document.getElementById('form-status');

form.addEventListener('submit', async (e) => {
 e.preventDefault();
 const data = new FormData(form);
 const res = await fetch(form.action, {
  method: form.method,
  body: data,
  headers: { 'Accept': 'application/json' }
 });
 status.classList.remove('hidden');
 if (res.ok) {
  status.textContent = 'Thank you! Your message has been sent.';
  status.className = 'mt-4 p-4 rounded-lg bg-green-100 text-green-800 dark:bg-green-900 dark:text-green-200';
  form.reset();
 } else {
  status.textContent = 'Oops! There was a problem sending your message.';
  status.className = 'mt-4 p-4 rounded-lg bg-red-100 text-red-800 dark:bg-red-900 dark:text-red-200';
 }
});
</script>

<div class="grid grid-cols-1 md:grid-cols-2 gap-4">
<div>
<label for="name" class="block text-sm font-medium mb-1">Name</label>
<input type="text" id="name" name="name" required placeholder="Your name" class="w-full px-4 py-2 border border-gray-300 dark:border-gray-600 rounded-lg bg-white dark:bg-gray-800 focus:ring-2 focus:ring-primary-500 focus:outline-none">
</div>
<div>
<label for="email" class="block text-sm font-medium mb-1">Email address</label>
<input type="email" id="email" name="email" required placeholder="name@example.com" class="w-full px-4 py-2 border border-gray-300 dark:border-gray-600 rounded-lg bg-white dark:bg-gray-800 focus:ring-2 focus:ring-primary-500 focus:outline-none">
</div>
</div>
<div>
<label for="message" class="block text-sm font-medium mb-1">Message</label>
<textarea id="message" name="message" rows="6" required placeholder="How can we help you?" class="w-full px-4 py-2 border border-gray-300 dark:border-gray-600 rounded-lg bg-white dark:bg-gray-800 focus:ring-2 focus:ring-primary-500 focus:outline-none"></textarea>
</div>
<input type="text" name="_gotcha" style="display:none">
<button type="submit" class="w-full md:w-auto px-8 py-2.5 bg-primary-600 hover:bg-primary-700 text-white font-medium rounded-lg transition-colors cursor-pointer">Send message</button>
</form>
</div>
