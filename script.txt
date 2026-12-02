// Small progressive enhancement: keep the footer year current without affecting file:// use.
const year = document.getElementById('year');
if (year) year.textContent = new Date().getFullYear();
