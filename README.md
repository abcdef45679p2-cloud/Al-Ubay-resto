<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Al Ubay — Kelezatan Cita Rasa Timur Tengah | Restoran Arab Autentik</title>
<meta name="description" content="Al Ubay menghadirkan nasi kebuli, mandhi, briyani, dan hidangan panggang khas Timur Tengah dengan rempah autentik dan beras Basmati berkualitas. Reservasi meja dan pesan antar langsung dari website.">
<meta property="og:title" content="Al Ubay — Kelezatan Timur Tengah, Hadir di Meja Anda">
<meta property="og:description" content="Racikan rempah pilihan, nasi Basmati berkualitas, dan hidangan istimewa khas Arab yang disajikan dengan penuh kehangatan.">
<meta property="og:type" content="website">
<meta property="og:locale" content="id_ID">
<meta name="theme-color" content="#A81720">
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Crect width='64' height='64' rx='14' fill='%23A81720'/%3E%3Cpath d='M44 12a20 20 0 1 0 8 26A22 22 0 0 1 44 12z' fill='%23D4A85A'/%3E%3Cpath d='M20 46c6-4 18-4 24 0' stroke='%23F8F4EC' stroke-width='3' fill='none' stroke-linecap='round'/%3E%3C/svg%3E">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,500;0,600;0,700;0,800;0,900;1,500;1,600;1,700&family=Manrope:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
<script src="https://fastly.jsdelivr.net/npm/echarts@5.5.1/dist/echarts.min.js" defer></script>
<noscript><style>.reveal{opacity:1!important;transform:none!important}</style></noscript>
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Restaurant",
  "name": "Al Ubay",
  "servesCuisine": ["Arabian", "Middle Eastern", "Nasi Kebuli", "Mandhi", "Briyani"],
  "priceRange": "$$",
  "slogan": "Menghadirkan Kehangatan Cita Rasa Timur Tengah."
}
</script>
<style>
/* ============================================================
   AL UBAY — Design system
   Palette: Arabian Red #A81720 / Crimson #C71925 / Gold #D4A85A
            Ivory #F8F4EC / Charcoal #151515 / White #FFFFFF
   ============================================================ */
:root{
  --red:#A81720; --red-deep:#8C121B; --crimson:#C71925; --gold:#D4A85A;
  --gold-soft:#E7CFA0; --ivory:#F8F4EC; --ivory-deep:#EFE6D6; --charcoal:#151515;
  --ink:#262019; --muted:#6F6355; --white:#FFFFFF; --line:rgba(21,21,21,.14);
  --line-gold:rgba(212,168,90,.45);
  --font-display:"Playfair Display",Georgia,"Times New Roman",serif;
  --font-body:"Manrope",system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;
  --shadow-soft:0 18px 50px -18px rgba(21,21,21,.32);
  --shadow-card:0 10px 30px -14px rgba(21,21,21,.28);
  --radius:10px; --radius-lg:18px;
}
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{
  font-family:var(--font-body); color:var(--ink); background:var(--ivory);
  line-height:1.65; font-size:16px; -webkit-font-smoothing:antialiased;
  overflow-x:hidden;
}
img{max-width:100%;display:block}
[hidden]{display:none!important}
a{color:inherit;text-decoration:none}
button{font-family:inherit;cursor:pointer;border:none;background:none;color:inherit}
input,select,textarea{font-family:inherit;font-size:15px}
ul{list-style:none}
h1,h2,h3,h4{font-family:var(--font-display);font-weight:700;line-height:1.18;color:var(--charcoal)}
.container{width:min(1200px,92%);margin-inline:auto}
.eyebrow{
  display:inline-flex;align-items:center;gap:.6rem;
  font-size:12px;font-weight:700;letter-spacing:.22em;text-transform:uppercase;color:var(--red);
  margin-bottom:1rem;
}
.eyebrow::before{content:"";width:34px;height:1px;background:var(--gold)}
.section-head{max-width:760px;margin-bottom:2.6rem}
.section-head h2{font-size:clamp(1.9rem,4.4vw,3.1rem);margin-bottom:.9rem}
.section-head p{color:var(--muted);font-size:1.02rem;max-width:62ch}
.section{padding:clamp(3.6rem,8vw,6.4rem) 0}
/* Buttons */
.btn{
  display:inline-flex;align-items:center;justify-content:center;gap:.55rem;
  padding:.92rem 1.7rem;border-radius:999px;font-weight:700;font-size:.95rem;
  transition:transform .22s ease,box-shadow .22s ease,background .22s ease,color .22s ease;
  border:1px solid transparent;white-space:nowrap;
}
.btn-primary{background:var(--red);color:var(--white)}
.btn-primary:hover{background:var(--crimson);transform:translateY(-2px);box-shadow:0 14px 28px -14px rgba(168,23,32,.65)}
.btn-gold{background:var(--gold);color:var(--charcoal)}
.btn-gold:hover{background:var(--gold-soft);transform:translateY(-2px)}
.btn-outline{border-color:rgba(255,255,255,.55);color:var(--white)}
.btn-outline:hover{background:rgba(255,255,255,.12);transform:translateY(-2px)}
.btn-outline-dark{border-color:var(--charcoal);color:var(--charcoal)}
.btn-outline-dark:hover{background:var(--charcoal);color:var(--ivory)}
.btn-sm{padding:.62rem 1.1rem;font-size:.86rem}
.btn[disabled]{opacity:.45;cursor:not-allowed;transform:none!important}
/* Reveal animation */
.reveal{opacity:0;transform:translateY(26px);transition:opacity .7s ease,transform .7s ease}
.reveal.in{opacity:1;transform:none}
@media (prefers-reduced-motion:reduce){
  html{scroll-behavior:auto}
  .reveal{opacity:1;transform:none;transition:none}
  *,*::before,*::after{animation:none!important;transition:none!important}
}
/* ============ Header / Navigation ============ */
.site-header{
  position:sticky;top:0;z-index:80;
  transition:background .3s ease,box-shadow .3s ease,padding .3s ease;
  padding:1.1rem 0;
}
.site-header.scrolled{background:rgba(248,244,236,.96);backdrop-filter:blur(10px);box-shadow:0 8px 30px -18px rgba(21,21,21,.4);padding:.65rem 0}
.nav-wrap{display:flex;align-items:center;justify-content:space-between;gap:1.5rem}
.brand{display:flex;align-items:center;gap:.7rem;color:var(--white)}
.site-header.scrolled .brand{color:var(--charcoal)}
.brand-mark{width:42px;height:42px;flex:none}
.brand-name{font-family:var(--font-display);font-size:1.45rem;font-weight:800;letter-spacing:.04em;line-height:1}
.brand-tag{font-size:10.5px;letter-spacing:.28em;text-transform:uppercase;color:var(--gold-soft);margin-top:3px}
.site-header.scrolled .brand-tag{color:var(--red)}
.nav-links{display:flex;align-items:center;gap:1.7rem}
.nav-links a{font-weight:600;font-size:.92rem;color:rgba(255,255,255,.92);position:relative;padding:.3rem 0}
.site-header.scrolled .nav-links a{color:var(--ink)}
.nav-links a::after{content:"";position:absolute;left:0;bottom:0;width:0;height:1.5px;background:var(--gold);transition:width .25s ease}
.nav-links a:hover::after,.nav-links a.active::after{width:100%}
.nav-actions{display:flex;align-items:center;gap:.85rem}
.cart-btn{position:relative;width:44px;height:44px;border-radius:50%;display:grid;place-items:center;border:1px solid rgba(255,255,255,.4);color:var(--white)}
.site-header.scrolled .cart-btn{border-color:var(--line);color:var(--charcoal)}
.cart-btn:hover{background:rgba(255,255,255,.14)}
.site-header.scrolled .cart-btn:hover{background:var(--ivory-deep)}
.cart-count{
  position:absolute;top:-4px;right:-4px;min-width:20px;height:20px;padding:0 5px;border-radius:999px;
  background:var(--gold);color:var(--charcoal);font-size:11px;font-weight:800;display:grid;place-items:center;
}
.hamburger{display:none;width:44px;height:44px;flex-direction:column;justify-content:center;gap:5px;align-items:center}
.hamburger span{width:22px;height:2px;background:var(--white);transition:.25s}
.site-header.scrolled .hamburger span{background:var(--charcoal)}
.mobile-menu{
  position:fixed;inset:0;z-index:75;background:var(--red-deep);color:var(--white);
  display:none;flex-direction:column;padding:7rem 8% 2rem;gap:.4rem;
}
.mobile-menu.open{display:flex}
.mobile-menu a{font-family:var(--font-display);font-size:1.7rem;padding:.7rem 0;border-bottom:1px solid rgba(255,255,255,.14)}
.mobile-menu .btn{margin-top:1.4rem}
/* ============ Hero ============ */
.hero{
  position:relative;background:radial-gradient(1200px 600px at 82% 18%,#C71925 0%,#A81720 46%,#7E0F18 100%);
  color:var(--white);margin-top:-78px;padding:clamp(9.5rem,17vw,12.5rem) 0 clamp(5rem,9vw,7.5rem);overflow:hidden;
}
.hero-grid{display:grid;grid-template-columns:1.05fr .95fr;gap:3rem;align-items:center}
.hero-eyebrow{color:var(--gold-soft);letter-spacing:.3em;font-size:.78rem;text-transform:uppercase;font-weight:700;display:flex;align-items:center;gap:.8rem;margin-bottom:1.4rem}
.hero-eyebrow::before{content:"";width:44px;height:1px;background:var(--gold)}
.hero h1{color:var(--white);font-size:clamp(2.3rem,5.4vw,4.2rem);font-weight:800;letter-spacing:-.01em;margin-bottom:1.4rem}
.hero h1 em{font-style:italic;color:var(--gold-soft)}
.hero p{color:rgba(255,255,255,.86);max-width:52ch;margin-bottom:2.2rem;font-size:1.05rem}
.hero-cta{display:flex;gap:1rem;flex-wrap:wrap}
.hero-stats{display:flex;gap:2.4rem;margin-top:2.8rem;flex-wrap:wrap}
.hero-stats .stat b{font-family:var(--font-display);font-size:1.7rem;display:block;color:var(--gold-soft)}
.hero-stats .stat span{font-size:.82rem;color:rgba(255,255,255,.72)}
.hero-media{position:relative}
.hero-img-frame{
  position:relative;border-radius:48% 52% 46% 54% / 42% 46% 54% 58%;overflow:hidden;
  box-shadow:0 40px 80px -30px rgba(0,0,0,.55);aspect-ratio:5/5.4;
}
.hero-img-frame img{width:100%;height:100%;object-fit:cover;transition:transform .8s ease}
.hero-media:hover .hero-img-frame img{transform:scale(1.05)}
.hero-ring{position:absolute;inset:-26px;border:1.5px solid var(--line-gold);border-radius:inherit;pointer-events:none}
.hero-badge{
  position:absolute;left:-18px;bottom:34px;background:var(--ivory);color:var(--charcoal);
  padding:1rem 1.2rem;border-radius:var(--radius);box-shadow:var(--shadow-soft);max-width:230px;
}
.hero-badge b{font-family:var(--font-display);font-size:1.05rem;display:block;color:var(--red)}
.hero-badge span{font-size:.8rem;color:var(--muted)}
.hero-deco{position:absolute;opacity:.14;pointer-events:none}
.curve-divider{display:block;width:100%;height:70px;margin-bottom:-1px}
/* ============ Brand intro / showcase ============ */
.intro{background:var(--ivory)}
.intro-grid{display:grid;grid-template-columns:.9fr 1.1fr;gap:3.5rem;align-items:center}
.intro-copy .lead{font-family:var(--font-display);font-style:italic;font-size:1.35rem;color:var(--red);margin-bottom:1.2rem}
.intro-copy p{color:var(--muted);margin-bottom:1rem}
.showcase{display:grid;grid-template-columns:repeat(2,1fr);gap:1.3rem}
.show-card{position:relative;border-radius:var(--radius);overflow:hidden;aspect-ratio:4/4.6;box-shadow:var(--shadow-card)}
.show-card:nth-child(2){transform:translateY(2.2rem)}
.show-card img{width:100%;height:100%;object-fit:cover;transition:transform .7s ease}
.show-card:hover img{transform:scale(1.06)}
.show-card figcaption{
  position:absolute;inset:auto 0 0 0;padding:1.1rem 1.2rem .9rem;
  background:linear-gradient(to top,rgba(21,21,21,.82),transparent);color:var(--white);
  font-family:var(--font-display);font-size:1.05rem;
}
/* ============ Signature menu ============ */
.menu-section{background:var(--white)}
.menu-tabs{display:flex;gap:.6rem;flex-wrap:wrap;margin-bottom:2rem}
.menu-tab{padding:.62rem 1.3rem;border-radius:999px;border:1px solid var(--line);font-weight:600;font-size:.9rem;color:var(--muted)}
.menu-tab.active{background:var(--red);color:var(--white);border-color:var(--red)}
.product-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:1.6rem}
.product-card{
  background:var(--ivory);border:1px solid rgba(212,168,90,.28);border-radius:var(--radius-lg);
  overflow:hidden;display:flex;flex-direction:column;transition:transform .28s ease,box-shadow .28s ease;
}
.product-card:hover{transform:translateY(-6px);box-shadow:var(--shadow-soft)}
.product-media{position:relative;aspect-ratio:1/1;overflow:hidden}
.product-media img{width:100%;height:100%;object-fit:cover;transition:transform .6s ease}
.product-card:hover .product-media img{transform:scale(1.06)}
.product-tag{position:absolute;top:12px;left:12px;background:rgba(21,21,21,.78);color:var(--gold-soft);font-size:.72rem;font-weight:700;letter-spacing:.08em;text-transform:uppercase;padding:.32rem .7rem;border-radius:999px}
.product-body{padding:1.25rem 1.3rem 1.4rem;display:flex;flex-direction:column;gap:.65rem;flex:1}
.product-body h3{font-size:1.18rem}
.product-body p{font-size:.88rem;color:var(--muted);flex:1}
.product-foot{display:flex;align-items:center;justify-content:space-between;gap:.8rem;margin-top:.4rem}
.price{font-family:var(--font-display);font-weight:800;font-size:1.18rem;color:var(--red)}
/* ============ Brand story ============ */
.story{position:relative;color:var(--white);padding:clamp(5rem,10vw,8rem) 0;overflow:hidden}
.story-bg{position:absolute;inset:0}
.story-bg img{width:100%;height:100%;object-fit:cover;filter:brightness(.52) saturate(1.05)}
.story::after{content:"";position:absolute;inset:0;background:linear-gradient(90deg,rgba(21,21,21,.88),rgba(21,21,21,.35) 60%,rgba(168,23,32,.28))}
.story-inner{position:relative;z-index:1;max-width:640px}
.story h2{color:var(--white);font-size:clamp(1.9rem,4.2vw,3rem);margin-bottom:1.2rem}
.story p{color:rgba(255,255,255,.85);margin-bottom:2rem}
/* ============ Gallery ============ */
.gallery-grid{display:grid;grid-template-columns:repeat(4,1fr);grid-auto-rows:210px;gap:1.1rem}
.g-item{position:relative;border-radius:var(--radius);overflow:hidden}
.g-item img{width:100%;height:100%;object-fit:cover;transition:transform .6s ease}
.g-item:hover img{transform:scale(1.05)}
.g-item figcaption{position:absolute;left:0;right:0;bottom:0;padding:.9rem 1.1rem;background:linear-gradient(to top,rgba(21,21,21,.8),transparent);color:var(--white);font-size:.86rem;font-weight:600}
.g-tall{grid-row:span 2}
.g-wide{grid-column:span 2}
/* ============ Delivery band ============ */
.delivery-band{background:var(--red);color:var(--white);border-radius:var(--radius-lg);padding:clamp(2.2rem,5vw,3.6rem);display:grid;grid-template-columns:1.2fr .8fr;gap:2rem;align-items:center}
.delivery-band h2{color:var(--white);font-size:clamp(1.6rem,3.4vw,2.5rem);margin-bottom:.9rem}
.delivery-band p{color:rgba(255,255,255,.85)}
.delivery-band .btn{justify-self:end}
/* ============ Advantages ============ */
.adv-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:1.5rem}
.adv-card{padding:1.8rem 1.5rem;border:1px solid var(--line);border-radius:var(--radius-lg);background:var(--white)}
.adv-icon{width:52px;height:52px;border-radius:14px;background:rgba(168,23,32,.1);display:grid;place-items:center;margin-bottom:1.1rem;color:var(--red)}
.adv-card h3{font-size:1.12rem;margin-bottom:.6rem}
.adv-card p{font-size:.88rem;color:var(--muted)}
/* ============ Testimonials ============ */
.testi-section{background:var(--charcoal);color:var(--white)}
.testi-section .section-head h2{color:var(--white)}
.testi-section .section-head p{color:rgba(255,255,255,.7)}
.testi-viewport{overflow:hidden}
.testi-track{display:flex;gap:1.5rem;transition:transform .45s ease}
.testi-card{flex:0 0 calc((100% - 3rem)/3);background:#221d18;border:1px solid rgba(212,168,90,.25);border-radius:var(--radius-lg);padding:1.8rem}
.testi-stars{color:var(--gold);letter-spacing:3px;margin-bottom:1rem}
.testi-card p{color:rgba(255,255,255,.85);font-size:.94rem;margin-bottom:1.3rem}
.testi-who{display:flex;align-items:center;gap:.9rem}
.testi-avatar{width:44px;height:44px;border-radius:50%;background:var(--red);color:var(--gold-soft);display:grid;place-items:center;font-weight:800;font-family:var(--font-display)}
.testi-who b{display:block;font-size:.92rem}
.testi-who span{font-size:.78rem;color:rgba(255,255,255,.6)}
.testi-nav{display:flex;gap:.7rem;margin-top:1.8rem}
.testi-nav button{width:44px;height:44px;border-radius:50%;border:1px solid rgba(255,255,255,.3);color:var(--white)}
.testi-nav button:hover{background:var(--red);border-color:var(--red)}
/* ============ Contact ============ */
.contact-grid{display:grid;grid-template-columns:1fr 1fr;gap:2.6rem}
.contact-card{background:var(--white);border:1px solid var(--line);border-radius:var(--radius-lg);padding:1.8rem}
.contact-card li{display:flex;gap:.9rem;margin-bottom:1.1rem;font-size:.92rem;align-items:flex-start}
.contact-card svg{flex:none;margin-top:3px;color:var(--red)}
.form-grid{display:grid;grid-template-columns:1fr 1fr;gap:1rem}
.form-field{display:flex;flex-direction:column;gap:.4rem}
.form-field.full{grid-column:1/-1}
.form-field label{font-size:.82rem;font-weight:700;letter-spacing:.04em;color:var(--charcoal)}
.form-field input,.form-field select,.form-field textarea{
  padding:.82rem 1rem;border:1px solid var(--line);border-radius:10px;background:var(--ivory);
}
.form-field input:focus,.form-field select:focus,.form-field textarea:focus{outline:2px solid var(--gold);border-color:var(--gold)}
.form-note{font-size:.8rem;color:var(--muted)}
.map-placeholder{margin-top:1.4rem;border:1.5px dashed var(--line-gold);border-radius:var(--radius);padding:2rem;text-align:center;color:var(--muted);font-size:.88rem;background:var(--ivory-deep)}
/* ============ Footer ============ */
.site-footer{background:#100D0B;color:rgba(255,255,255,.78);padding:4rem 0 1.6rem}
.footer-grid{display:grid;grid-template-columns:1.4fr 1fr 1fr 1.2fr;gap:2.4rem;margin-bottom:2.6rem}
.site-footer h4{color:var(--white);font-size:1.02rem;margin-bottom:1.1rem}
.site-footer a{color:rgba(255,255,255,.72);font-size:.9rem}
.site-footer a:hover{color:var(--gold-soft)}
.footer-col li{margin-bottom:.6rem}
.footer-brand p{font-size:.9rem;color:rgba(255,255,255,.62);margin:1rem 0 1.2rem;max-width:34ch}
.social-row{display:flex;gap:.8rem}
.social-row a{width:38px;height:38px;border-radius:50%;border:1px solid rgba(255,255,255,.25);display:grid;place-items:center}
.social-row a:hover{background:var(--red);border-color:var(--red)}
.footer-bottom{border-top:1px solid rgba(255,255,255,.12);padding-top:1.5rem;display:flex;justify-content:space-between;gap:1rem;flex-wrap:wrap;font-size:.82rem;color:rgba(255,255,255,.55)}
.tagline{color:var(--gold-soft);font-family:var(--font-display);font-style:italic}
/* ============ Generic utilities ============ */
.d-none{display:none!important}
.view{display:none}
.view.active{display:block}
@media(min-width:768px){.d-md-inline-flex{display:inline-flex!important}}
.empty-state{padding:2.4rem;text-align:center;color:var(--muted);background:var(--white);border-radius:var(--radius)}
.demo-banner{background:rgba(212,168,90,.14);border:1px solid var(--line-gold);color:#6b4d1d;padding:.9rem 1.1rem;border-radius:var(--radius);font-size:.86rem;margin-bottom:1.3rem}

/* ============ Subpage hero ============ */
.page-hero{background:linear-gradient(135deg,#8C121B,#A81720 55%,#C71925);color:var(--white);padding:clamp(7rem,13vw,9rem) 0 clamp(2.4rem,5vw,3.4rem)}
.page-hero h1{color:var(--white);font-size:clamp(1.9rem,4.2vw,3rem);margin-bottom:.8rem}
.page-hero p{color:rgba(255,255,255,.84);max-width:64ch}
.page-hero .eyebrow{color:var(--gold-soft)}

/* ============ Cart drawer ============ */
.drawer-overlay{position:fixed;inset:0;background:rgba(21,21,21,.55);opacity:0;pointer-events:none;transition:opacity .3s;z-index:90}
.drawer-overlay.show{opacity:1;pointer-events:auto}
.cart-drawer{position:fixed;top:0;right:0;height:100d;width:min(420px,92vw);background:var(--ivory);z-index:95;transform:translateX(100%);transition:transform .34s ease;display:flex;flex-direction:column;box-shadow:-20px 0 60px rgba(0,0,0,.3)}
.cart-drawer.open{transform:none}
.drawer-head{display:flex;align-items:center;justify-content:space-between;padding:1.4rem 1.5rem;border-bottom:1px solid var(--line)}
.drawer-head h2{font-size:1.3rem}
.drawer-close{font-size:1.8rem;line-height:1;color:var(--muted)}
.drawer-body{flex:1;overflow-y:auto;padding:1.2rem 1.5rem}
.drawer-foot{border-top:1px solid var(--line);padding:1.2rem 1.5rem;background:var(--white)}
.cart-line{display:grid;grid-template-columns:74px 1fr auto;gap:.9rem;align-items:center;padding:.8rem 0;border-bottom:1px dashed var(--line)}
.cart-line img{width:74px;height:74px;border-radius:10px;object-fit:cover}
.cart-line b{font-family:var(--font-display);font-size:.98rem;display:block}
.cart-line .mini-price{color:var(--red);font-weight:700;font-size:.88rem}
.qty-ctrl{display:inline-flex;align-items:center;gap:.55rem;margin-top:.4rem}
.qty-ctrl button{width:26px;height:26px;border-radius:8px;border:1px solid var(--line);font-weight:800;display:grid;place-items:center}
.qty-ctrl button:hover{background:var(--red);color:var(--white)}
.line-remove{font-size:.78rem;color:var(--muted);text-decoration:underline}
.line-remove:hover{color:var(--red)}
.cart-empty{text-align:center;padding:3rem 1rem;color:var(--muted)}
.cart-empty svg{margin:0 auto 1rem;opacity:.5}
.totals-row{display:flex;justify-content:space-between;font-size:.92rem;margin-bottom:.45rem}
.totals-row.grand{font-family:var(--font-display);font-size:1.25rem;font-weight:800;color:var(--red);border-top:1px solid var(--line);padding-top:.7rem;margin-top:.7rem}

/* ============ Product modal ============ */
.modal-overlay{position:fixed;inset:0;background:rgba(21,21,21,.62);z-index:100;display:none;align-items:center;justify-content:center;padding:1.2rem}
.modal-overlay.show{display:flex}
.modal{background:var(--white);border-radius:var(--radius-lg);width:min(860px,100%);max-height:88dvh;overflow-y:auto;display:grid;grid-template-columns:1fr 1fr}
.modal-media{position:relative;min-height:320px}
.modal-media img{width:100%;height:100%;object-fit:cover}
.modal-info{padding:2rem 1.9rem}
.modal-info h2{font-size:1.7rem;margin-bottom:.6rem}
.modal-info .desc{color:var(--muted);font-size:.94rem;margin-bottom:1.2rem}
.modal-close{position:absolute;top:12px;right:14px;width:36px;height:36px;border-radius:50%;background:rgba(255,255,255,.9);font-size:1.3rem;z-index:2}

/* ============ Toast ============ */
.toast-root{position:fixed;bottom:22px;left:50%;transform:translateX(-50%);z-index:120;display:flex;flex-direction:column;gap:.6rem;align-items:center}
.toast{background:var(--charcoal);color:var(--ivory);padding:.85rem 1.4rem;border-radius:999px;font-size:.88rem;box-shadow:var(--shadow-soft);animation:toastIn .3s ease}
.toast.good{background:var(--red)}
@keyframes toastIn{from{opacity:0;transform:translateY(12px)}to{opacity:1;transform:none}}

/* ============ Forms / panels ============ */
.panel-form{background:var(--white);border:1px solid var(--line);border-radius:var(--radius-lg);padding:clamp(1.4rem,3vw,2.2rem)}
.panel-form h2{font-size:1.5rem;margin-bottom:1.4rem}
.panel-side{display:flex;flex-direction:column;gap:1.4rem}
.side-card{background:var(--white);border:1px solid var(--line);border-radius:var(--radius-lg);padding:1.6rem}
.side-card h3{font-size:1.12rem;margin-bottom:1rem}
.lookup-row{display:flex;gap:.7rem}
.lookup-row input{flex:1;padding:.75rem 1rem;border:1px solid var(--line);border-radius:10px;background:var(--ivory)}
.lookup-row.wide{max-width:640px;margin:1.4rem 0}
.lookup-result{margin-top:1.2rem}
.reserv-layout{display:grid;grid-template-columns:1.5fr 1fr;gap:1.8rem;align-items:start}
.slot-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:.55rem}
.slot-btn{padding:.62rem .4rem;border:1px solid var(--line);border-radius:10px;font-size:.82rem;font-weight:600;background:var(--ivory)}
.slot-btn.selected{background:var(--red);color:var(--white);border-color:var(--red)}
.slot-btn:disabled{opacity:.38;cursor:not-allowed;text-decoration:line-through}
.area-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:.8rem}
.area-opt{display:block;border:1px solid var(--line);border-radius:var(--radius);padding:1rem;cursor:pointer}
.area-opt:has(input:checked){border-color:var(--red);background:rgba(168,23,32,.06)}
.area-opt b{display:block;margin-bottom:.3rem;font-size:.92rem}
.area-opt span{font-size:.78rem;color:var(--muted)}
.preorder-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:.6rem}
.preorder-grid label{display:flex;gap:.6rem;align-items:center;font-size:.86rem;border:1px solid var(--line);padding:.65rem .8rem;border-radius:10px}
.mini-list .mini-item{border-bottom:1px dashed var(--line);padding:.8rem 0;font-size:.85rem}
.mini-item b{display:block}
.badge{display:inline-block;padding:.22rem .7rem;border-radius:999px;font-size:.74rem;font-weight:700;letter-spacing:.03em}
.badge.red{background:rgba(168,23,32,.1);color:var(--red)}
.badge.green{background:rgba(31,116,60,.12);color:#1F743C}
.badge.gold{background:rgba(212,168,90,.18);color:#8a6420}
.badge.gray{background:rgba(21,21,21,.08);color:var(--muted)}

/* ============ Checkout ============ */
.checkout-grid{display:grid;grid-template-columns:1.5fr 1fr;gap:1.8rem;align-items:start;margin-bottom:1.6rem}
.steps{display:flex;gap:.5rem;flex-wrap:wrap;margin-bottom:1.6rem}
.step{padding:.55rem 1.1rem;border-radius:999px;background:var(--white);border:1px solid var(--line);font-size:.84rem;font-weight:600;color:var(--muted)}
.step.active{background:var(--red);color:var(--white);border-color:var(--red)}
.pay-options{display:grid;gap:.8rem;margin-bottom:1.4rem}
.pay-opt{display:grid;grid-template-columns:auto 1fr;gap:.8rem;border:1px solid var(--line);border-radius:var(--radius);padding:1rem 1.2rem;cursor:pointer}
.pay-opt:has(input:checked){border-color:var(--red);background:rgba(168,23,32,.05)}
.pay-opt span{grid-column:2;font-size:.82rem;color:var(--muted)}
.order-review{background:var(--ivory);border-radius:var(--radius);padding:1.2rem 1.4rem}
.order-review li{display:flex;justify-content:space-between;gap:1rem;font-size:.9rem;padding:.35rem 0}
.result-wrap{text-align:center;padding:1.6rem 1rem 2rem}
.result-wrap .ok-icon{width:74px;height:74px;border-radius:50%;background:rgba(31,116,60,.12);color:#1F743C;display:grid;place-items:center;margin:0 auto 1.2rem}
.result-wrap h2{margin-bottom:.6rem}
.result-wrap .order-id{font-family:var(--font-display);font-size:1.3rem;color:var(--red);letter-spacing:.06em;margin:.6rem 0}

/* ============ Tracking timeline ============ */
.track-tabs{display:flex;gap:.6rem;margin-bottom:1.4rem}
.timeline{background:var(--white);border:1px solid var(--line);border-radius:var(--radius-lg);padding:1.8rem;max-width:720px}
.tl-item{display:grid;grid-template-columns:38px 1fr;gap:1rem;position:relative;padding-bottom:1.6rem}
.tl-item::before{content:"";position:absolute;left:18px;top:34px;bottom:0;width:2px;background:var(--line)}
.tl-item:last-child::before{display:none}
.tl-dot{width:38px;height:38px;border-radius:50%;display:grid;place-items:center;background:var(--ivory);border:1px solid var(--line);color:var(--muted);z-index:1}
.tl-item.done .tl-dot{background:var(--red);color:var(--white);border-color:var(--red)}
.tl-item.current .tl-dot{background:var(--gold);color:var(--charcoal);border-color:var(--gold)}
.tl-body b{display:block}
.tl-body span{font-size:.82rem;color:var(--muted)}

/* ============ Admin ============ */
.login-card{max-width:420px;margin:3rem auto;background:var(--white);border:1px solid var(--line);border-radius:var(--radius-lg);padding:2.2rem;display:flex;flex-direction:column;gap:1rem}
.admin-topbar{display:flex;justify-content:space-between;align-items:center;gap:1rem;flex-wrap:wrap;margin-bottom:1.4rem}
.admin-topbar h2{font-size:1.6rem}
.admin-tabs{display:flex;gap:.55rem;flex-wrap:wrap;margin-bottom:1.6rem}
.stat-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:1.2rem;margin-bottom:1.6rem}
.stat-card{background:var(--white);border:1px solid var(--line);border-radius:var(--radius-lg);padding:1.4rem}
.stat-card b{font-family:var(--font-display);font-size:1.8rem;color:var(--red);display:block}
.stat-card span{font-size:.82rem;color:var(--muted)}
.admin-table{width:100%;border-collapse:collapse;background:var(--white);border-radius:var(--radius-lg);overflow:hidden;font-size:.88rem}
.admin-table th,.admin-table td{padding:.85rem 1rem;border-bottom:1px solid var(--line);text-align:left}
.admin-table th{background:var(--ivory-deep);font-size:.78rem;text-transform:uppercase;letter-spacing:.06em}
.admin-table img{width:52px;height:52px;object-fit:cover;border-radius:8px}
.admin-table input[type=number]{width:90px;padding:.4rem .5rem;border:1px solid var(--line);border-radius:8px}
.chart-box{background:var(--white);border:1px solid var(--line);border-radius:var(--radius-lg);padding:1.4rem;height:320px;margin-bottom:1.6rem}
.switch{display:inline-flex;align-items:center;gap:.5rem;cursor:pointer;font-size:.82rem}
.switch input{accent-color:var(--red)}
.doc-block{background:var(--charcoal);color:#e9e0cf;border-radius:var(--radius-lg);padding:1.6rem;overflow-x:auto;font-size:.82rem;line-height:1.6}
.doc-block code,.doc-block pre{font-family:ui-monospace,"SF Mono",Menlo,monospace}
.doc-block pre{white-space:pre;margin:.6rem 0}
.doc-table{width:100%;border-collapse:collapse;font-size:.82rem;margin-bottom:1.2rem}
.doc-table th,.doc-table td{border:1px solid rgba(255,255,255,.18);padding:.5rem .8rem;text-align:left}

/* ============ Responsive ============ */
@media(max-width:1024px){
  .hero-grid{grid-template-columns:1fr;gap:2.6rem}
  .hero-media{max-width:520px;margin-inline:auto}
  .intro-grid{grid-template-columns:1fr;gap:2.2rem}
  .product-grid{grid-template-columns:repeat(2,1fr)}
  .adv-grid{grid-template-columns:repeat(2,1fr)}
  .reserv-layout,.checkout-grid,.contact-grid{grid-template-columns:1fr}
  .footer-grid{grid-template-columns:1fr 1fr}
  .modal{grid-template-columns:1fr}
  .modal-media{min-height:240px}
  .stat-grid{grid-template-columns:repeat(2,1fr)}
  .testi-card{flex-basis:calc((100% - 1.5rem)/2)}
}
@media(max-width:768px){
  .nav-links{display:none}
  .hamburger{display:flex}
  .nav-actions .btn{display:none}
  .gallery-grid{grid-template-columns:repeat(2,1fr);grid-auto-rows:170px}
  .g-wide{grid-column:span 2}
  .delivery-band{grid-template-columns:1fr}
  .delivery-band .btn{justify-self:start}
  .area-grid{grid-template-columns:1fr}
  .slot-grid{grid-template-columns:repeat(3,1fr)}
  .preorder-grid{grid-template-columns:1fr}
  .form-grid{grid-template-columns:1fr}
  .form-field.full{grid-column:auto}
  .testi-card{flex-basis:100%}
  .menu-toolbar{flex-direction:column;align-items:stretch}
  .hero-badge{left:8px;bottom:16px;max-width:190px;padding:.8rem 1rem}
}
@media(max-width:560px){
  .product-grid{grid-template-columns:1fr}
  .showcase{grid-template-columns:1fr}
  .show-card:nth-child(2){transform:none}
  .adv-grid{grid-template-columns:1fr}
  .stat-grid{grid-template-columns:1fr}
  .hero-cta .btn{width:100%}
  .footer-grid{grid-template-columns:1fr}
  .cart-line{grid-template-columns:60px 1fr auto}
  .cart-line img{width:60px;height:60px}
  .steps{flex-direction:column}
  .steps .step{text-align:center}
}
</style>
</head>
<body>

<!-- ===================== Header ===================== -->
<header class="site-header" id="siteHeader">
  <div class="container nav-wrap">
    <a href="#/" class="brand" aria-label="Al Ubay Beranda">
      <svg class="brand-mark" viewBox="0 0 64 64" aria-hidden="true">
        <rect width="64" height="64" rx="14" fill="#A81720"/>
        <path d="M44 12a20 20 0 1 0 8 26A22 22 0 0 1 44 12z" fill="#D4A85A"/>
        <path d="M20 46c6-4 18-4 24 0" stroke="#F8F4EC" stroke-width="3" fill="none" stroke-linecap="round"/>
      </svg>
      <span>
        <span class="brand-name">Al Ubay</span>
        <span class="brand-tag d-block">Arabian Kitchen</span>
      </span>
    </a>
    <nav class="nav-links" aria-label="Navigasi utama">
      <a href="#/" data-nav="home">Beranda</a>
      <a href="#/#tentang" data-nav="tentang">Tentang Kami</a>
      <a href="#/menu" data-nav="menu">Menu</a>
      <a href="#/reservasi" data-nav="reservasi">Reservasi</a>
      <a href="#/checkout" data-nav="checkout">Pesan Antar</a>
      <a href="#/#kontak" data-nav="kontak">Kontak</a>
    </nav>
    <div class="nav-actions">
      <button class="cart-btn" id="cartOpenBtn" aria-label="Buka keranjang belanja">
        <svg width="21" height="21" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="9" cy="21" r="1.4"/><circle cx="18" cy="21" r="1.4"/><path d="M2 3h3l2.4 12.4a1.6 1.6 0 0 0 1.6 1.3h8.8a1.6 1.6 0 0 0 1.6-1.3L22 7H6"/></svg>
        <span class="cart-count" id="cartCount">0</span>
      </button>
      <a href="#/menu" class="btn btn-gold btn-sm d-none d-md-inline-flex">Pesan Sekarang</a>
      <button class="hamburger" id="hamburger" aria-label="Buka menu mobile" aria-expanded="false">
        <span></span><span></span><span></span>
      </button>
    </div>
  </div>
</header>
<nav class="mobile-menu" id="mobileMenu" aria-label="Menu mobile">
  <a href="#/">Beranda</a>
  <a href="#/#tentang">Tentang Kami</a>
  <a href="#/menu">Menu</a>
  <a href="#/reservasi">Reservasi Meja</a>
  <a href="#/checkout">Pesan Antar</a>
  <a href="#/lacak">Lacak Pesanan</a>
  <a href="#/#kontak">Kontak</a>
  <a href="#/admin" style="font-size:.95rem;opacity:.75">Dasbor Admin</a>
  <a href="#/menu" class="btn btn-gold">Pesan Sekarang</a>
</nav>

<!-- ===================== Cart drawer ===================== -->
<div class="drawer-overlay" id="drawerOverlay"></div>
<aside class="cart-drawer" id="cartDrawer" aria-label="Keranjang belanja" aria-hidden="true">
  <div class="drawer-head">
    <h2>Keranjang Anda</h2>
    <button class="drawer-close" id="cartCloseBtn" aria-label="Tutup keranjang">&times;</button>
  </div>
  <div class="drawer-body" id="cartItemsWrap"></div>
  <div class="drawer-foot" id="cartFoot"></div>
</aside>

<!-- ===================== Product modal ===================== -->
<div class="modal-overlay" id="productModalOverlay">
  <div class="modal" role="dialog" aria-modal="true" aria-labelledby="pmTitle" id="productModal"></div>
</div>

<!-- Toast -->
<div class="toast-root" id="toastRoot" aria-live="polite"></div>

<main>
<!-- ===================== VIEW: HOME ===================== -->
<section class="view active" id="view-home">

  <!-- Hero -->
  <div class="hero" id="beranda">
    <div class="hero-deco" style="top:12%;left:6%;width:180px;opacity:.1">
      <svg viewBox="0 0 100 100"><path d="M50 2C20 18 8 44 50 98 92 44 80 18 50 2z" fill="#D4A85A"/></svg>
    </div>
    <div class="container hero-grid">
      <div class="hero-copy">
        <span class="hero-eyebrow">Restoran Arab Autentik</span>
        <h1>Kelezatan Timur Tengah, <em>Hadir di Meja Anda.</em></h1>
        <p>Rasakan kehangatan cita rasa autentik Arab melalui racikan rempah pilihan, nasi Basmati berkualitas, dan hidangan istimewa yang disajikan dengan penuh kehangatan.</p>
        <div class="hero-cta">
          <a href="#/menu" class="btn btn-gold">Jelajahi Menu</a>
          <a href="#/reservasi" class="btn btn-outline">Reservasi Meja</a>
        </div>
        <div class="hero-stats">
          <div class="stat"><b>11+</b><span>Hidangan Racikan Rempah</span></div>
          <div class="stat"><b>100%</b><span>Beras Basmati Pilihan</span></div>
          <div class="stat"><b>3 Area</b><span>Lesehan · Reguler · VIP</span></div>
        </div>
      </div>
      <div class="hero-media">
        <div class="hero-ring"></div>
        <div class="hero-img-frame">
          <img src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/KWPTb7fd6ogZqTx0NKJl8clQgFc" alt="Hidangan utama nasi kebuli lengkap dengan ayam bakar, kambing, dan pelengkap khas Arab di piring tembaga" fetchpriority="high">
        </div>
        <div class="hero-badge">
          <b>Racikan Hari Ini</b>
          <span>Nasi Kebuli Kambing Muda — rempah ditumis segar setiap pagi.</span>
        </div>
      </div>
    </div>
  </div>
  <svg class="curve-divider" viewBox="0 0 1440 70" preserveAspectRatio="none" aria-hidden="true"><path d="M0,40 C360,80 1080,0 1440,44 L1440,70 L0,70 Z" fill="#F8F4EC"/></svg>

  <!-- Brand intro -->
  <section class="section intro" id="tentang">
    <div class="container intro-grid">
      <div class="intro-copy reveal">
        <span class="eyebrow">Mengenal Al Ubay</span>
        <h2>Mengenal Keautentikan Al Ubay</h2>
        <p class="lead">Tradisi Rasa, Kualitas dalam Setiap Sajian.</p>
        <p>Al Ubay menghadirkan pengalaman kuliner Timur Tengah dengan perpaduan rempah autentik, bahan berkualitas, dan pelayanan modern. Setiap hidangan diracik untuk menghadirkan cita rasa istimewa dalam setiap momen kebersamaan.</p>
        <a href="#/menu" class="btn btn-outline-dark btn-sm" style="margin-top:.8rem">Lihat Ragam Hidangan</a>
      </div>
      <div class="showcase" id="showcaseGrid" aria-label="Hidangan unggulan"></div>
    </div>
  </section>

  <!-- Signature menu -->
  <section class="section menu-section" id="menu-preview">
    <div class="container">
      <div class="section-head reveal">
        <span class="eyebrow">Menu Andalan</span>
        <h2>The Art of Arabian Cuisine</h2>
        <p>Diracik dari resep warisan rempah Timur Tengah, disajikan dalam tiga pengalaman: porsi personal, nampan berbagi, serta pelengkap dan minuman khas.</p>
      </div>
      <div class="menu-tabs" id="homeMenuTabs">
        <button class="menu-tab active" data-filter="all">Semua</button>
        <button class="menu-tab" data-filter="personal">Menu Personal</button>
        <button class="menu-tab" data-filter="share">Nampan / Sharing</button>
        <button class="menu-tab" data-filter="extras">Pelengkap &amp; Minuman</button>
      </div>
      <div class="product-grid" id="homeMenuGrid"></div>
      <div style="text-align:center;margin-top:2.4rem">
        <a href="#/menu" class="btn btn-outline-dark">Lihat Menu Lengkap</a>
      </div>
    </div>
  </section>

  <!-- Brand story -->
  <section class="story" id="cerita">
    <div class="story-bg"><img src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/GEE1bX2tWoMAJ7x122BlozTtgdo" alt="Daging kambing panggang berasap di atas arang, hidangan khas Al Ubay" loading="lazy"></div>
    <div class="container story-inner reveal">
      <span class="hero-eyebrow">Cerita Al Ubay</span>
      <h2>Bukan Sekadar Hidangan. Ini Adalah Pengalaman Rasa.</h2>
      <p>Dari aroma rempah yang menggugah hingga kelembutan daging dalam setiap sajian, Al Ubay menghadirkan pengalaman kuliner yang layak dinikmati bersama orang-orang istimewa.</p>
      <a href="#/#tentang" class="btn btn-gold">Kenali Cerita Kami</a>
    </div>
  </section>

  <!-- Gallery -->
  <section class="section" id="galeri">
    <div class="container">
      <div class="section-head reveal">
        <span class="eyebrow">Galeri Rasa</span>
        <h2>Momen dari Dapur dan Meja Makan</h2>
      </div>
      <div class="gallery-grid reveal">
        <figure class="g-item g-wide g-tall"><img src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/XSZhbdMdfol9cNxTyHblkIqwglf" alt="Nampan besar nasi kebuli kambing Sultan untuk 5 hingga 6 porsi" loading="lazy"><figcaption>Nampan Kambing Sultan</figcaption></figure>
        <figure class="g-item"><img src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/Z2DFbly18og57ZxWwXRlNLthgVh" alt="Rempah tradisional Arab: kapulaga, kayu manis, saffron, dan jintan" loading="lazy"><figcaption>Rempah Pilihan</figcaption></figure>
        <figure class="g-item"><img src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/B5vDbBfV8oQ5ElxV6WllhUqCgRc" alt="Ayam panggang dengan arang menyala dan rempah" loading="lazy"><figcaption>Ayam Bakar Arang</figcaption></figure>
        <figure class="g-item"><img src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/FMQ1bbtjCoVmvHxRZ3ZlopY3gxh" alt="Teh Adeni susu rempah dengan buih dan kayu manis" loading="lazy"><figcaption>Teh Adeni</figcaption></figure>
        <figure class="g-item g-wide"><img src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/CR9LbKRwsoxvTFx5YXSlulmpg6g" alt="Suasana dalam restoran Al Ubay dengan lampu lentera dan bangku beludru" loading="lazy"><figcaption>Suasana Ruang Makan</figcaption></figure>
      </div>
    </div>
  </section>

  <!-- Delivery band -->
  <section class="section" style="padding-top:0">
    <div class="container">
      <div class="delivery-band reveal">
        <div>
          <span class="hero-eyebrow">Pesan Antar</span>
          <h2>Lebih Praktis, Langsung dari Dapur Al Ubay.</h2>
          <p>Pilih hidangan favorit, atur keranjang, dan terima pesanan di rumah. Pembayaran QRIS, transfer virtual account, atau bayar di tempat.</p>
        </div>
        <a href="#/checkout" class="btn btn-gold">Mulai Pesan Antar</a>
      </div>
    </div>
  </section>

  <!-- Advantages -->
  <section class="section" id="keunggulan" style="padding-top:0">
    <div class="container">
      <div class="section-head reveal"><span class="eyebrow">Keunggulan</span><h2>Mengapa Memilih Al Ubay?</h2></div>
      <div class="adv-grid">
        <article class="adv-card reveal">
          <div class="adv-icon"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><path d="M12 2c3 4 6 6.5 6 11a6 6 0 0 1-12 0c0-4.5 3-7 6-11z"/><path d="M9 14c1 1.5 5 1.5 6 0"/></svg></div>
          <h3>Cita Rasa Autentik</h3>
          <p>Resep khas Timur Tengah dengan racikan rempah pilihan yang ditumis segar setiap hari.</p>
        </article>
        <article class="adv-card reveal">
          <div class="adv-icon"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><path d="M3 11l9-7 9 7"/><path d="M5 10v9h14v-9"/><path d="M9 19v-5h6v5"/></svg></div>
          <h3>Bahan Berkualitas</h3>
          <p>Menggunakan bahan segar dan beras Basmati berkualitas untuk tekstur pulen dan aroma sempurna.</p>
        </article>
        <article class="adv-card reveal">
          <div class="adv-icon"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><rect x="3" y="5" width="18" height="16" rx="2"/><path d="M8 3v4M16 3v4M3 10h18"/></svg></div>
          <h3>Reservasi Tanpa Antre</h3>
          <p>Pesan meja dan pilih area tempat duduk secara online sebelum tiba di restoran.</p>
        </article>
        <article class="adv-card reveal">
          <div class="adv-icon"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><path d="M5 12h14M13 6l6 6-6 6"/><circle cx="12" cy="12" r="10"/></svg></div>
          <h3>Pesan Langsung dari Website</h3>
          <p>Pemesanan praktis tanpa bergantung pada aplikasi pihak ketiga; riwayat dan status terpantau.</p>
        </article>
      </div>
    </div>
  </section>

  <!-- Testimonials -->
  <section class="section testi-section" id="testimoni">
    <div class="container">
      <div class="section-head reveal">
        <span class="eyebrow" style="color:var(--gold)">Testimoni</span>
        <h2>Cerita Kelezatan dari Pelanggan Kami</h2>
        <p>Ulasan berikut adalah konten contoh (demo) hingga ulasan pelanggan asli terkumpul.</p>
      </div>
      <div class="testi-viewport reveal">
        <div class="testi-track" id="testiTrack"></div>
      </div>
      <div class="testi-nav">
        <button id="testiPrev" aria-label="Ulasan sebelumnya">&larr;</button>
        <button id="testiNext" aria-label="Ulasan berikutnya">&rarr;</button>
      </div>
    </div>
  </section>

  <!-- Contact -->
  <section class="section" id="kontak">
    <div class="container">
      <div class="section-head reveal"><span class="eyebrow">Hubungi Kami</span><h2>Kunjungi Al Ubay</h2></div>
      <div class="contact-grid">
        <div class="contact-card reveal">
          <ul>
            <li><svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><path d="M12 21s7-6.2 7-11a7 7 0 1 0-14 0c0 4.8 7 11 7 11z"/><circle cx="12" cy="10" r="2.5"/></svg><div><b>Alamat (konfigurasi pemilik)</b><br>Contoh: Jl. Contoh No. 00, Kel. Contoh, Kec. Contoh, Jakarta. Ganti dengan alamat resmi restoran sebelum tayang publik.</div></li>
            <li><svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2"/></svg><div><b>Jam Operasional (contoh)</b><br>Senin – Minggu, 10.00 – 22.00 WIB</div></li>
            <li><svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><path d="M21 12a9 9 0 1 1-9-9"/><path d="M21 3l-9 9"/></svg><div><b>WhatsApp (nomor contoh)</b><br><a href="https://wa.me/62812345678901" target="_blank" rel="noopener">+62 812-3456-78901 (ganti dengan nomor resmi)</a></div></li>
          </ul>
          <div class="map-placeholder">Ikon peta — Google Maps akan tertampil di sini setelah pemilik menambahkan alamat resmi dan menyematkan iframe peta.</div>
        </div>
        <form class="contact-card reveal" id="contactForm" novalidate>
          <h3 style="font-size:1.2rem;margin-bottom:1.2rem">Kirim Pesan</h3>
          <div class="form-grid">
            <div class="form-field"><label for="cfName">Nama</label><input id="cfName" name="name" required placeholder="Nama lengkap Anda"></div>
            <div class="form-field"><label for="cfPhone">Nomor WhatsApp</label><input id="cfPhone" name="phone" inputmode="tel" required placeholder="08xxxxxxxxxx"></div>
            <div class="form-field full"><label for="cfMsg">Pesan</label><textarea id="cfMsg" name="message" rows="4" required placeholder="Tuliskan pertanyaan atau permintaan Anda"></textarea></div>
          </div>
          <p class="form-note" style="margin:.9rem 0">Mode demo: pesan tersimpan di perangkat ini, belum terkirim ke server.</p>
          <button type="submit" class="btn btn-primary">Kirim Pesan</button>
        </form>
      </div>
    </div>
  </section>
</section>

<!-- ===================== VIEW: MENU ===================== -->
<section class="view" id="view-menu">
  <div class="page-hero">
    <div class="container">
      <span class="eyebrow" style="color:var(--gold-soft)">Katalog Menu</span>
      <h1>Daftar Hidangan Al Ubay</h1>
      <p>Pilih hidangan personal, nampan berbagi, atau pelengkap dan minuman khas. Ketuk kartu untuk melihat detail.</p>
    </div>
  </div>
  <div class="container section" style="padding-top:2.4rem">
    <div class="menu-toolbar">
      <div class="menu-tabs" id="catalogTabs">
        <button class="menu-tab active" data-filter="all">Semua</button>
        <button class="menu-tab" data-filter="personal">Menu Personal</button>
        <button class="menu-tab" data-filter="share">Nampan / Sharing</button>
        <button class="menu-tab" data-filter="extras">Pelengkap &amp; Minuman</button>
      </div>
      <div class="search-box">
        <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><circle cx="11" cy="11" r="7"/><path d="M20 20l-3.5-3.5"/></svg>
        <input type="search" id="catalogSearch" placeholder="Cari hidangan, mis. kebuli atau teh...">
      </div>
    </div>
    <div class="product-grid" id="catalogGrid"></div>
    <p id="catalogEmpty" class="empty-state" hidden>Tidak ada hidangan yang cocok dengan pencarian Anda.</p>
  </div>
</section>

<!-- ===================== VIEW: RESERVASI ===================== -->
<section class="view" id="view-reservasi">
  <div class="page-hero">
    <div class="container">
      <span class="eyebrow" style="color:var(--gold-soft)">Reservasi Meja</span>
      <h1>Amankan Meja Anda, Nikmati Momen Tanpa Antre.</h1>
      <p>Pilih tanggal, waktu, dan area tempat duduk. Ketersediaan slot dihitung dari data reservasi tersimpan (mode demo).</p>
    </div>
  </div>
  <div class="container section" style="padding-top:2.4rem">
    <div class="reserv-layout">
      <form class="panel-form" id="resvForm" novalidate>
        <h2>Formulir Reservasi</h2>
        <div class="form-grid">
          <div class="form-field"><label for="rvDate">Tanggal Reservasi</label><input type="date" id="rvDate" required></div>
          <div class="form-field"><label for="rvGuests">Jumlah Tamu</label><select id="rvGuests" required><option value="">Pilih jumlah</option><option>1–2 orang</option><option>3–4 orang</option><option>5–6 orang</option><option>7–10 orang</option><option>10+ orang (gabung beberapa meja)</option></select></div>
          <div class="form-field full"><label>Waktu Reservasi</label><div class="slot-grid" id="slotGrid"></div><p class="form-note" id="slotNote"></p></div>
          <div class="form-field full"><label>Area Tempat Duduk</label><div class="area-grid" id="areaGrid">
            <label class="area-opt"><input type="radio" name="area" value="lesehan" required><b>Area Lesehan</b><span>Lesempetan bersih dengan bantal dan hiasan khas Timur Tengah.</span></label>
            <label class="area-opt"><input type="radio" name="area" value="reguler"><b>Area Meja Reguler</b><span>Meja kayu nyaman untuk keluarga dan rombongan kecil.</span></label>
            <label class="area-opt"><input type="radio" name="area" value="vip"><b>Area VIP / Keluarga</b><span>Ruang lebih privat dengan kapasitas besar.</span></label>
          </div></div>
          <div class="form-field"><label for="rvName">Nama Pelanggan</label><input id="rvName" required placeholder="Nama sesuai KTP / pesanan"></div>
          <div class="form-field"><label for="rvPhone">Nomor WhatsApp</label><input id="rvPhone" inputmode="tel" required placeholder="08xxxxxxxxxx"></div>
          <div class="form-field full"><label for="rvNotes">Permintaan Khusus</label><textarea id="rvNotes" rows="3" placeholder="Contoh: dekat jendela, kursi anak, ulang tahun, atau acara keluarga."></textarea></div>
          <div class="form-field full"><label>Pre-order Makanan (opsional)</label><div class="preorder-grid" id="preorderGrid"></div></div>
        </div>
        <p class="form-note" style="margin:.9rem 0">Mode demo: reservasi disimpan lokal di browser. Saat Supabase aktif, slot dikunci melalui constraint database untuk mencegah double booking.</p>
        <button type="submit" class="btn btn-primary">Buat Reservasi</button>
      </form>
      <aside class="panel-side">
        <div class="side-card">
          <h3>Cek Status Reservasi</h3>
          <div class="lookup-row">
            <input id="resvLookup" placeholder="Masukkan kode RSV-XXXXXX">
            <button class="btn btn-gold btn-sm" id="resvLookupBtn">Cek</button>
          </div>
          <div id="resvLookupResult" class="lookup-result"></div>
        </div>
        <div class="side-card">
          <h3>Reservasi Saya</h3>
          <div id="myReservList" class="mini-list"></div>
        </div>
      </aside>
    </div>
  </div>
</section>

<!-- ===================== VIEW: CHECKOUT ===================== -->
<section class="view" id="view-checkout">
  <div class="page-hero">
    <div class="container">
      <span class="eyebrow" style="color:var(--gold-soft)">Pesan Antar</span>
      <h1>Keranjang &amp; Pembayaran</h1>
      <p>Tinjau pesanan, lengkapi data pengiriman, dan pilih metode pembayaran.</p>
    </div>
  </div>
  <div class="container section" style="padding-top:2.4rem">
    <div class="steps" id="coSteps"><span class="step active" data-step="1">1. Keranjang</span><span class="step" data-step="2">2. Data Kirim</span><span class="step" data-step="3">3. Pembayaran</span><span class="step" data-step="4">Selesai</span></div>
    <div class="checkout-grid">
      <div class="panel-form" id="coCartPanel"></div>
      <aside class="panel-side" id="coSummaryPanel"></aside>
    </div>
    <div class="panel-form" id="coFormPanel" hidden>
      <h2>Data Pengiriman &amp; Kontak</h2>
      <div class="form-grid">
        <div class="form-field"><label for="coName">Nama Penerima</label><input id="coName" required placeholder="Nama lengkap"></div>
        <div class="form-field"><label for="coPhone">Nomor WhatsApp</label><input id="coPhone" inputmode="tel" required placeholder="08xxxxxxxxxx"></div>
        <div class="form-field full"><label for="coAddress">Alamat Pengiriman</label><textarea id="coAddress" rows="3" placeholder="Nama jalan, nomor rumah, RT/RW, kelurahan, kecamatan, patokan."></textarea></div>
        <div class="form-field"><label for="coMethod">Metode Pengambilan</label><select id="coMethod" required><option value="">Pilih metode</option><option value="delivery">Antar Kurir (dari dapur)</option><option value="pickup">Ambil Sendiri di Restoran</option></select></div>
        <div class="form-field"><label for="coZone">Zona Pengantaran</label><select id="coZone"><option value="near">Sekitar radius 3 km — Rp8.000</option><option value="far">Radius 3–6 km — Rp12.000</option></select></div>
        <div class="form-field"><label for="coTime">Waktu Pengantaran</label><select id="coTime" required><option value="">Pilih waktu</option></select></div>
        <div class="form-field full"><label for="coNote">Catatan Pesanan (opsional)</label><textarea id="coNote" rows="2" placeholder="Contoh: kurang pedas, tambah saus, antar ke belakang rumah."></textarea></div>
      </div>
      <div style="display:flex;gap:1rem;margin-top:1.2rem">
        <button class="btn btn-outline-dark" id="coBackToCart">Kembali ke Keranjang</button>
        <button class="btn btn-primary" id="coToPayment">Lanjut ke Pembayaran</button>
      </div>
    </div>
    <div class="panel-form" id="coPayPanel" hidden>
      <h2>Metode Pembayaran</h2>
      <div class="demo-banner">Simulasi demo: tidak ada transaksi pembayaran sungguhan. Tidak ada kode QR aktif dan tidak ada saldonya yang bergerak. Produksi akan menghubungkan gateway resmi (mis. QRIS Merchant / Virtual Account).</div>
      <div class="pay-options" id="payOptions">
        <label class="pay-opt"><input type="radio" name="pay" value="qris" checked><b>QRIS</b><span>Pindai kode QR saat pesanan tiba di tahap pembayaran (gateway menyusul).</span></label>
        <label class="pay-opt"><input type="radio" name="pay" value="transfer"><b>Transfer Bank / Virtual Account</b><span>Nomor VA otomatis diterbitkan oleh gateway pada tahap produksi.</span></label>
        <label class="pay-opt"><input type="radio" name="pay" value="cod"><b>Bayar di Tempat (COD)</b><span>Bayar tunai atau kartu saat pesanan diterima atau ambil sendiri.</span></label>
      </div>
      <div class="order-review" id="coReview"></div>
      <div style="display:flex;gap:1rem;margin-top:1.2rem">
        <button class="btn btn-outline-dark" id="coBackToForm">Kembali</button>
        <button class="btn btn-primary" id="coSubmit">Buat Pesanan (Demo)</button>
      </div>
    </div>
    <div class="panel-form" id="coResultPanel" hidden>
      <div class="result-wrap" id="coResult"></div>
      <div style="display:flex;gap:1rem;flex-wrap:wrap">
        <a href="#/lacak" class="btn btn-primary">Lacak Pesanan</a>
        <a href="#/menu" class="btn btn-outline-dark">Pesan Lagi</a>
      </div>
    </div>
  </div>
</section>

<!-- ===================== VIEW: TRACKING ===================== -->
<section class="view" id="view-lacak">
  <div class="page-hero">
    <div class="container">
      <span class="eyebrow" style="color:var(--gold-soft)">Pelacakan</span>
      <h1>Lacak Pesanan &amp; Reservasi Anda</h1>
      <p>Masukkan kode pesanan (AU-…) atau kode reservasi (RSV-…).</p>
    </div>
  </div>
  <div class="container section" style="padding-top:2.4rem">
    <div class="track-tabs"><button class="menu-tab active" data-track="order">Pesanan Antar</button><button class="menu-tab" data-track="resv">Reservasi Meja</button></div>
    <div class="lookup-row wide">
      <input id="trackInput" placeholder="Contoh: AU-20261202-AB12 atau RSV-X7K2P9">
      <button class="btn btn-primary" id="trackBtn">Lacak Sekarang</button>
    </div>
    <div id="trackResult" class="lookup-result"></div>
  </div>
</section>

<!-- ===================== VIEW: ADMIN ===================== -->
<section class="view" id="view-admin">
  <div class="container section" style="padding-top:6rem">
    <div id="adminLoginWrap">
      <div class="login-card">
        <h2>Masuk Admin</h2>
        <p class="form-note">Mode demo lokal. Produksi: Supabase Auth + Row Level Security (hanya role <code>admin</code>) yang membuka dashboard ini.</p>
        <div class="form-field"><label for="adEmail">Email</label><input id="adEmail" type="email" value="admin@alubay.id" autocomplete="username"></div>
        <div class="form-field"><label for="adPass">Kata Sandi</label><input id="adPass" type="password" value="admin123" autocomplete="current-password"></div>
        <p class="form-note">Kredensial demo: <code>admin@alubay.id</code> / <code>admin123</code></p>
        <button class="btn btn-primary" id="adLoginBtn" style="width:100%">Masuk Dashboard</button>
      </div>
    </div>
    <div id="adminDash" hidden>
      <div class="admin-topbar">
        <div><h2>Dashboard Operasional Al Ubay</h2><span class="form-note">Data demo lokal (localStorage). Sambungkan ke Supabase untuk produksi.</span></div>
        <button class="btn btn-outline-dark btn-sm" id="adLogoutBtn">Keluar</button>
      </div>
      <div class="admin-tabs">
        <button class="menu-tab active" data-atab="ringkasan">Ringkasan</button>
        <button class="menu-tab" data-atab="menu">Menu &amp; Produk</button>
        <button class="menu-tab" data-atab="reservasi">Reservasi</button>
        <button class="menu-tab" data-atab="pesanan">Pesanan Antar</button>
        <button class="menu-tab" data-atab="banner">Banner Promo</button>
        <button class="menu-tab" data-atab="backend">Arsitektur Backend</button>
      </div>
      <div class="admin-pane" data-pane="ringkasan" id="paneRingkasan"></div>
      <div class="admin-pane" data-pane="menu" hidden id="paneMenu"></div>
      <div class="admin-pane" data-pane="reservasi" hidden id="paneReservasi"></div>
      <div class="admin-pane" data-pane="pesanan" hidden id="panePesanan"></div>
      <div class="admin-pane" data-pane="banner" hidden id="paneBanner"></div>
      <div class="admin-pane" data-pane="backend" hidden id="paneBackend"></div>
    </div>
  </div>
</section>
</main>

<!-- ===================== Footer ===================== -->
<footer class="site-footer">
  <div class="container">
    <div class="footer-grid">
      <div class="footer-brand">
        <a href="#/" class="brand" style="color:var(--white)">
          <svg class="brand-mark" viewBox="0 0 64 64" aria-hidden="true"><rect width="64" height="64" rx="14" fill="#A81720"/><path d="M44 12a20 20 0 1 0 8 26A22 22 0 0 1 44 12z" fill="#D4A85A"/><path d="M20 46c6-4 18-4 24 0" stroke="#F8F4EC" stroke-width="3" fill="none" stroke-linecap="round"/></svg>
          <span class="brand-name">Al Ubay</span>
        </a>
        <p>Restoran autentik Timur Tengah dengan nasi kebuli, mandhi, briyani, dan hidangan panggang khas. Dibuat untuk momen kebersamaan yang hangat.</p>
        <div class="social-row">
          <a href="#" aria-label="Instagram"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><rect x="3" y="3" width="18" height="18" rx="5"/><circle cx="12" cy="12" r="4"/><circle cx="17.5" cy="6.5" r=".8" fill="currentColor"/></svg></a>
          <a href="https://wa.me/62812345678901" aria-label="WhatsApp"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><path d="M4 20l1.2-4A8 8 0 1 1 12 20c-1.5 0-2.9-.4-4.1-1L4 20z"/><path d="M9 9c.5 2.5 3.5 5 6 5.5l1-1.6-2-1-1 .7a6 6 0 0 1-2.6-2.6l.7-1-1-2z"/></svg></a>
          <a href="#" aria-label="Facebook"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><path d="M14 8h3V4h-3a4 4 0 0 0-4 4v2H7v4h3v6h4v-6h3l1-4h-4V8.5A.5.5 0 0 1 14 8z"/></svg></a>
        </div>
      </div>
      <div class="footer-col">
        <h4>Navigasi</h4>
        <ul>
          <li><a href="#/">Beranda</a></li>
          <li><a href="#/#tentang">Tentang Kami</a></li>
          <li><a href="#/menu">Menu</a></li>
          <li><a href="#/reservasi">Reservasi</a></li>
          <li><a href="#/checkout">Pesan Antar</a></li>
          <li><a href="#/lacak">Lacak Pesanan</a></li>
          <li><a href="#/admin">Dasbor Admin</a></li>
        </ul>
      </div>
      <div class="footer-col">
        <h4>Kategori Menu</h4>
        <ul>
          <li><a href="#/menu">Menu Personal</a></li>
          <li><a href="#/menu">Nampan / Sharing</a></li>
          <li><a href="#/menu">Pelengkap &amp; Minuman</a></li>
          <li><a href="#/reservasi">Reservasi Meja</a></li>
        </ul>
      </div>
      <div class="footer-col">
        <h4>Kontak (Konfigurasi Pemilik)</h4>
        <ul>
          <li>Alamat: contoh alamat resmi akan ditampilkan di sini.</li>
          <li>WhatsApp: +62 812-3456-78901 (contoh)</li>
          <li>Jam: Senin–Minggu, 10.00–22.00 WIB (contoh)</li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <span>© 2026 Al Ubay. Seluruh hak cipta dilindungi.</span>
      <span class="tagline">Al Ubay — Menghadirkan Kehangatan Cita Rasa Timur Tengah.</span>
    </div>
  </div>
</footer>

<script>
"use strict";
/* ============================================================
   DATA LAYER — static catalog + local persistence helpers.
   NOTE: This build runs in DEMO LOCAL MODE (localStorage).
   The commented adapter in the admin "Backend" pane documents
   how each table maps to Supabase (Postgres + Auth + Storage + RLS).
   ============================================================ */
const IMG = {
  hero:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/KWPTb7fd6ogZqTx0NKJl8clQgFc",
  kebGulaiAyam:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/NKBSb4luuoIEsZxywHoltRMXgPf",
  kebGulaiKambing:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/UtQObTNVzod56MxarLElmBDBgwb",
  kebGulaiBeef:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/J6hVbVPJ0owPTDxVw7Ylin5XgGb",
  nampanAyam:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/QxmjbR9Vpo8sWRxsMk1lWXO2g7g",
  nampanKambing:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/XSZhbdMdfol9cNxTyHblkIqwglf",
  sambosa:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/B06bbG2Jgo4xwjx3tuplS3SXg5f",
  maryam:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/JNGZbSVioomvAUxtTHOlG4y2gAv",
  tehAdeni:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/FMQ1bbtjCoVmvHxRZ3ZlopY3gxh",
  esKurma:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/GmLIbCDKForrITx0eIxl1fpFgBf",
  mandhi:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/KH6Qbp7vlo1xAxxDJKxlSR5kg2t",
  briyani:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/KciobQwX4oBlisxwKRhl8hMugde"
};
const CATEGORIES = {
  personal:{label:"Menu Personal", tag:"Personal"},
  share:{label:"Nampan / Sharing", tag:"Sharing"},
  extras:{label:"Pelengkap & Minuman", tag:"Pelengkap"}
};
/* Product catalog. `price` in IDR. Images are permanent CDN assets. */
const PRODUCTS = [
  {id:"kebuli-ayam", cat:"personal", name:"Kebuli Ayam Bakar Rempah", price:32000, img:IMG.kebGulaiAyam, tag:"Terlaris",
   desc:"Nasi Basmati kuning berbumbu rempah kebuli, dilengkapi ayam bakar berbumbu khas, bawang goreng, dan irisan tomat segar."},
  {id:"kebuli-kambing", cat:"personal", name:"Kebuli Kambing Muda Empuk", price:48000, img:IMG.kebGulaiKambing, tag:"Favorit",
   desc:"Daging kambing muda empuk dimasak perlahan dengan kuah rempah yang kaya, disajikan di atas nasi kebuli beraroma jintan dan ketumbar."},
  {id:"kebuli-beef", cat:"personal", name:"Kebuli Beef Slice", price:45000, img:IMG.kebGulaiBeef,
   desc:"Irisan daging sapi marinasi rempah khas Arab dengan saus gurih; lembut di lidah dan cocok bagi penggemar daging sapi."},
  {id:"mandhi-ayam", cat:"personal", name:"Nasi Mandhi Ayam Bakar", price:38000, img:IMG.mandhi, tag:"Khas Yaman",
   desc:"Nasi mandhi beraroma asap khas Yaman dengan ayam bakar berkulit garing, sambal hijau pedas, dan jeruk nipis segar."},
  {id:"briyani-kambing", cat:"personal", name:"Nasi Briyani Kambing", price:46000, img:IMG.briyani,
   desc:"Nasi briyani berwarna saffron berlapis rempah, dilengkapi daging kambing tumis, kismis, dan taburan goreng bawang."},
  {id:"nampan-ayam", cat:"share", name:"Nampan Kebuli Ayam (3–4 Porsi)", price:115000, img:IMG.nampanAyam, tag:"Untuk Berbagi",
   desc:"Nampan lengkap 3–4 orang: nasi kebuli ayam, potongan ayam bakar, roti maryam, acar, dan sambal pilihan."},
  {id:"nampan-kambing", cat:"share", name:"Nampan Kebuli Kambing Sultan (5–6 Porsi)", price:245000, img:IMG.nampanKambing, tag:"Sultan",
   desc:"Sajian Sultan untuk 5–6 orang: nasi kebuli, kambing panggang, ayam bakar, hidangan pendamping, dan pelengkap minuman."},
  {id:"sambosa", cat:"extras", name:"Sambosa Daging", price:18000, img:IMG.sambosa,
   desc:"Pastry renyah berlapis berisi daging cincang berbumbu rempah, disajikan hangat bersama saus cabai segar."},
  {id:"roti-maryam", cat:"extras", name:"Roti Maryam Cokelat Keju", price:15000, img:IMG.maryam,
   desc:"Roti maryam berlapis renyah dengan cokelat leleh dan keju mozarella, ditaburi gula halus; nikmati selagi hangat."},
  {id:"teh-adeni", cat:"extras", name:"Teh Adeni Susu Rempah", price:14000, img:IMG.tehAdeni,
   desc:"Teh susu khas Aden yang direbus dengan kapulaga, kayu manis, dan cengkeh; hangat, harum, dan menenangkan."},
  {id:"es-kurma", cat:"extras", name:"Es Kurma Susu", price:16000, img:IMG.esKurma,
   desc:"Susu dingin dengan potongan kurma pilihan dan taburan kayu manis; manis alami dari buah kurma."}
];
const TESTIMONIALS = [
  {name:"Ayu Lestari", origin:"Jakarta", rating:5, text:"Nasi kebuli kambingnya empuk dan rempahnya terasa sampai suapan terakhir. Suasana restorannya nyaman untuk makan bersama keluarga."},
  {name:"Muhammad Fadli", origin:"Depok", rating:5, text:"Pesan Nampan Sultan untuk arisan kantor; porsinya besar dan tetap hangat saat tiba. Sambosa-nya renyah, pasti pesan ulang."},
  {name:"Sarah Putri", origin:"Bogor", rating:4, text:"Teh Adeni-nya hangat dan harum kapulaga. Reservasi online membuat kami tidak perlu menunggu meja saat tiba."},
  {name:"Rizki Ramadhan", origin:"Tangerang", rating:5, text:"Mandhi ayamnya punya aroma asap yang khas, nasinya pulen. Rekomendasi bagi yang merindukan masakan Timur Tengah."}
];
const ORDER_STAGES = [
  {key:"diterima", label:"Pesanan Diterima", desc:"Pesanan masuk dan menunggu konfirmasi dapur."},
  {key:"diproses", label:"Sedang Diproses", desc:"Tim melakukan verifikasi pesanan dan pembayaran."},
  {key:"dimasak", label:"Sedang Dimasak", desc:"Dapur meracik hidangan sesuai pesanan."},
  {key:"siap_kirim", label:"Siap Dikirim", desc:"Pesanan selesai dikemas dan menunggu kurir."},
  {key:"dikirim", label:"Dalam Perjalanan", desc:"Kurir sedang menuju alamat pengiriman."},
  {key:"selesai", label:"Pesanan Selesai", desc:"Pesanan diterima. Selamat menikmati."}
];
const RESV_STATUS = {
  menunggu:{label:"Menunggu Konfirmasi", cls:"gold"},
  dikonfirmasi:{label:"Dikonfirmasi", cls:"green"},
  ditolak:{label:"Ditolak", cls:"red"}
};
const SLOT_TIMES = ["10:00","10:30","11:00","11:30","12:00","12:30","13:00","13:30","14:00","14:30","15:00","15:30","16:00","16:30","17:00","17:30","18:00","18:30","19:00","19:30","20:00","20:30","21:00"];
const RESV_CAPACITY = {lesehan:2, reguler:2, vip:1}; // demo capacity per slot & area
/* ---------- small helpers ---------- */
const $ = (s, el=document) => el.querySelector(s);
const $$ = (s, el=document) => Array.from(el.querySelectorAll(s));
const rupiah = n => "Rp" + Number(n).toLocaleString("id-ID");
const genId = (prefix) => prefix + "-" + new Date().toISOString().slice(0,10).replaceAll("-","") + "-" + Math.random().toString(36).slice(2,6).toUpperCase();
const pad2 = n => String(n).padStart(2,"0");
const fmtDT = iso => { const d=new Date(iso); return d.toLocaleString("id-ID",{day:"2-digit",month:"short",hour:"2-digit",minute:"2-digit"}); };
const todayStr = () => new Date().toISOString().slice(0,10);
const getProduct = id => PRODUCTS.find(p=>p.id===id);
/* ============================================================
   STORE — localStorage persistence (demo backend).
   Replace these functions with Supabase calls in production:
     products  -> supabase.from('products').select()
     orders    -> supabase.from('orders').insert(...)
     RLS policies restrict inserts/updates per role (see admin pane).
   ============================================================ */
const DB = {
  cart:"ab_cart", orders:"ab_orders", resv:"ab_reservations",
  overrides:"ab_product_overrides", banner:"ab_banner", admin:"ab_admin", seeded:"ab_seeded"
};
const load = (key, def) => { try { const v = localStorage.getItem(key); return v ? JSON.parse(v) : def; } catch(e){ return def; } };
const save = (key, val) => { try { localStorage.setItem(key, JSON.stringify(val)); } catch(e){} };

/* ---------- Cart ---------- */
const getCart = () => load(DB.cart, {items:{}, note:""});
const saveCart = c => save(DB.cart, c);
const cartCount = () => Object.values(getCart().items).reduce((a,b)=>a+b,0);
const cartLines = () => {
  const {items} = getCart();
  return Object.entries(items).map(([id,qty]) => {
    const p = effectiveProduct(id);
    return p ? {...p, qty} : null;
  }).filter(Boolean);
};
const cartSubtotal = () => cartLines().reduce((sum,l)=>sum + l.price*l.qty, 0);
function addToCart(id, qty=1){
  const cart = getCart();
  cart.items[id] = (cart.items[id]||0) + qty;
  saveCart(cart); refreshCartUI(); toast("Ditambahkan ke keranjang","good");
}
function setQty(id, qty){
  const cart = getCart();
  if(qty<=0){ delete cart.items[id]; } else { cart.items[id]=qty; }
  saveCart(cart); refreshCartUI();
}
function removeLine(id){ const cart=getCart(); delete cart.items[id]; saveCart(cart); refreshCartUI(); }
const clearCart = () => saveCart({items:{}, note:""});

/* ---------- Products (with admin overrides) ---------- */
const getOverrides = () => load(DB.overrides, {});
function effectiveProduct(id){
  const base = getProduct(id);
  const ov = getOverrides()[id] || {};
  if(!base){ return ov.custom ? {id, cat:"personal", tag:"", img:IMG.hero, desc:"", available:true, ...ov} : null; }
  return {...base, ...ov};
}
function allEffectiveProducts(){
  const base = PRODUCTS.map(p => effectiveProduct(p.id));
  const custom = Object.entries(getOverrides())
    .filter(([id,o])=>o.custom && !getProduct(id))
    .map(([id,o])=>effectiveProduct(id));
  return [...base, ...custom];
}
function saveOverride(id, patch){
  const ov = getOverrides();
  ov[id] = {...(ov[id]||{}), ...patch};
  save(DB.overrides, ov);
}

/* ---------- Orders ---------- */
const listOrders = () => load(DB.orders, []);
const saveOrders = arr => save(DB.orders, arr);
function saveOrder(o){ const arr=listOrders(); arr.unshift(o); saveOrders(arr); }
function mutateOrder(id, patch){
  const arr = listOrders().map(o => o.id===id ? {...o, ...patch} : o);
  saveOrders(arr);
}

/* ---------- Reservations ---------- */
const listReservations = () => load(DB.resv, []);
const saveReservations = arr => save(DB.resv, arr);
function saveReservation(r){ const arr=listReservations(); arr.unshift(r); saveReservations(arr); }
function mutateReservation(id, patch){
  const arr = listReservations().map(r => r.id===id ? {...r, ...patch} : r);
  saveReservations(arr);
}
/* Demo capacity check: count active (not rejected) reservations on same date/time/area. */
function slotOccupied(date, time, area){
  return listReservations().filter(r => r.date===date && r.time===time && r.area===area && r.status!=="ditolak").length;
}

/* ---------- Fees & tax (demo rules) ---------- */
const deliveryFee = (method, zone) => method==="pickup" ? 0 : (zone==="far" ? 12000 : 8000);
const calcTax = subtotal => Math.round(subtotal * 0.11); // PPN 11% (illustrative calculation)

/* ---------- Banner settings ---------- */
const getBanner = () => load(DB.banner, {enabled:true, text:"Promo Pembuka: gratis Teh Adeni untuk pesanan Nampan Kambing Sultan — syarat & ketentuan berlaku (demo)."});

/* ---------- Demo seed data so admin dashboard is not empty on first run ---------- */
function seedDemo(){
  if(load(DB.seeded,false)) return;
  const now = Date.now();
  const demoOrders = [
    {id:"AU-DEMO01-AX92", customer:"Budi Santoso", phone:"081211112222", method:"delivery", zone:"near", time:"Hari ini, 11.00–13.00",
     items:[{id:"kebuli-kambing",qty:1},{id:"teh-adeni",qty:2}], subtotal:76000, fee:8000, tax:8360, total:92360,
     pay:"qris", payStatus:"dibayar", status:"dimasak", timestamps:{diterima:new Date(now-52*60000).toISOString(),diproses:new Date(now-40*60000).toISOString(),dimasak:new Date(now-18*60000).toISOString()}, createdAt:new Date(now-52*60000).toISOString(), note:""},
    {id:"AU-DEMO02-MK48", customer:"Kartika Dewi", phone:"081233334444", method:"pickup", zone:"near", time:"Besok, 10.00–12.00",
     items:[{id:"nampan-ayam",qty:1},{id:"sambosa",qty:2}], subtotal:151000, fee:0, tax:16610, total:167610,
     pay:"cod", payStatus:"menunggu", status:"diterima", timestamps:{diterima:new Date(now-12*60000).toISOString()}, createdAt:new Date(now-12*60000).toISOString(), note:"Ambil sendiri."}
  ];
  const demoResv = [
    {id:"RSV-DEMO7X2K", date:todayStr(), time:"18:30", area:"reguler", guests:"3–4 orang", name:"Keluarga Hartono", phone:"081255556666",
     notes:"Ulang tahun kecil, minta dekorasi sederhana.", preorder:["kebuli-kambing"], status:"menunggu", createdAt:new Date(now-90*60000).toISOString()}
  ];
  saveOrders(demoOrders); saveReservations(demoResv); save(DB.seeded, true);
}
/* ============================================================
   UI — router, renders, cart drawer, modal, interactions
   ============================================================ */
const ROUTES = {
  home:{view:"#view-home", nav:"home"},
  menu:{view:"#view-menu", nav:"menu"},
  reservasi:{view:"#view-reservasi", nav:"reservasi"},
  checkout:{view:"#view-checkout", nav:"checkout"},
  lacak:{view:"#view-lacak", nav:""},
  admin:{view:"#view-admin", nav:""}
};
let currentRoute = "home";

function route(){
  const raw = location.hash || "#/";
  let name = "home", anchor = null;
  if(raw.startsWith("#/#")){ anchor = raw.slice(2); name = "home"; }
  else {
    const seg = raw.replace(/^#\//,"").split("/")[0];
    name = ROUTES[seg] ? seg : "home";
  }
  currentRoute = name;
  $$(".view").forEach(v=>v.classList.remove("active"));
  $(ROUTES[name].view).classList.add("active");
  $$(".nav-links a").forEach(a=>a.classList.toggle("active", a.dataset.nav===ROUTES[name].nav));
  $("#siteHeader").classList.toggle("scrolled", name!=="home" || window.scrollY>40);
  $("#mobileMenu").classList.remove("open");
  window.scrollTo({top:0, behavior:"instant"});
  if(name==="menu") renderCatalog();
  if(name==="checkout") renderCheckout();
  if(name==="reservasi") renderReservation();
  if(name==="lacak") renderTrackingStub();
  if(name==="admin") renderAdmin();
  if(anchor){
    requestAnimationFrame(()=>{ const t=document.getElementById(anchor); if(t) t.scrollIntoView({behavior:"smooth"}); });
  }
  observeReveals();
}

/* ---------- Toast ---------- */
function toast(msg, kind=""){
  const el = document.createElement("div");
  el.className = "toast " + kind; el.textContent = msg;
  $("#toastRoot").appendChild(el);
  setTimeout(()=>{ el.style.opacity="0"; el.style.transition="opacity .3s"; setTimeout(()=>el.remove(),320); }, 2400);
}

/* ---------- Reveal observer ---------- */
let revealObserver;
function observeReveals(){
  if(!("IntersectionObserver" in window)){ $$(".reveal").forEach(e=>e.classList.add("in")); return; }
  revealObserver = revealObserver || new IntersectionObserver(entries=>{
    entries.forEach(en=>{ if(en.isIntersecting){ en.target.classList.add("in"); revealObserver.unobserve(en.target); } });
  },{threshold:.12});
  $$(".view.active .reveal:not(.in)").forEach(e=>revealObserver.observe(e));
}

/* ---------- Product card renderer ---------- */
function productCard(p){
  const off = p.available === false;
  return `<article class="product-card reveal">
    <div class="product-media">
      ${p.tag?`<span class="product-tag">${p.tag}</span>`:""}
      <img src="${p.img}" alt="${p.name} — hidangan ${CATEGORIES[p.cat].label} di Al Ubay" loading="lazy">
    </div>
    <div class="product-body">
      <h3>${p.name}</h3>
      <p>${p.desc}</p>
      <div class="product-foot">
        <span class="price">${rupiah(p.price)}</span>
        <div style="display:flex;gap:.5rem">
          <button class="btn btn-outline-dark btn-sm" data-detail="${p.id}" ${off?"disabled":""}>Detail</button>
          <button class="btn btn-primary btn-sm" data-add="${p.id}" ${off?"disabled":""}>${off?"Habis":"+ Keranjang"}</button>
        </div>
      </div>
    </div>
  </article>`;
}

/* ---------- Home renders ---------- */
function renderShowcase(){
  const picks = ["kebuli-kambing","kebuli-ayam","mandhi-ayam","briyani-kambing"];
  $("#showcaseGrid").innerHTML = picks.map(id=>{
    const p = effectiveProduct(id);
    return `<figure class="show-card reveal"><img src="${p.img}" alt="${p.name}" loading="lazy"><figcaption>${p.name}</figcaption></figure>`;
  }).join("");
}
let homeFilter = "all";
function renderHomeMenu(){
  const list = allEffectiveProducts().filter(p=>homeFilter==="all" || p.cat===homeFilter).slice(0,6);
  $("#homeMenuGrid").innerHTML = list.map(productCard).join("");
  observeReveals();
}

/* ---------- Catalog (menu view) ---------- */
let catFilter = "all", catQuery = "";
function renderCatalog(){
  const list = allEffectiveProducts().filter(p=>{
    const okCat = catFilter==="all" || p.cat===catFilter;
    const okQ = !catQuery || (p.name + " " + p.desc).toLowerCase().includes(catQuery);
    return okCat && okQ;
  });
  $("#catalogEmpty").hidden = list.length>0;
  $("#catalogGrid").innerHTML = list.map(productCard).join("");
  observeReveals();
}

/* ---------- Product modal ---------- */
let modalQty = 1;
function openProduct(id){
  const p = effectiveProduct(id); if(!p) return;
  modalQty = 1;
  $("#productModal").innerHTML = `
    <div class="modal-media">
      <button class="modal-close" data-close-modal aria-label="Tutup">&times;</button>
      <img src="${p.img}" alt="${p.name}" loading="lazy">
    </div>
    <div class="modal-info">
      <span class="product-tag" style="position:static;display:inline-block;margin-bottom:.8rem">${CATEGORIES[p.cat].label}</span>
      <h2 id="pmTitle">${p.name}</h2>
      <div class="price" style="font-size:1.5rem;margin-bottom:1rem">${rupiah(p.price)}</div>
      <p class="desc">${p.desc}</p>
      <div class="qty-ctrl" style="margin:1.2rem 0">
        <button data-modal-qty="-1" aria-label="Kurangi">−</button>
        <b id="modalQty">1</b>
        <button data-modal-qty="1" aria-label="Tambah">+</button>
      </div>
      <div style="display:flex;gap:.8rem;flex-wrap:wrap">
        <button class="btn btn-primary" data-add="${p.id}">Tambah ke Keranjang</button>
        <a href="#/reservasi" class="btn btn-outline-dark" onclick="closeModal()">Reservasi dengan Menu Ini</a>
      </div>
    </div>`;
  $("#productModalOverlay").classList.add("show");
  document.body.style.overflow = "hidden";
}
function closeModal(){ $("#productModalOverlay").classList.remove("show"); document.body.style.overflow=""; }

/* ---------- Cart drawer ---------- */
function openDrawer(){ $("#cartDrawer").classList.add("open"); $("#drawerOverlay").classList.add("show"); document.body.style.overflow="hidden"; }
function closeDrawer(){ $("#cartDrawer").classList.remove("open"); $("#drawerOverlay").classList.remove("show"); document.body.style.overflow=""; }
function refreshCartUI(){
  $("#cartCount").textContent = cartCount();
  const lines = cartLines();
  const wrap = $("#cartItemsWrap");
  if(!lines.length){
    wrap.innerHTML = `<div class="cart-empty">
      <svg width="46" height="46" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><circle cx="9" cy="21" r="1.4"/><circle cx="18" cy="21" r="1.4"/><path d="M2 3h3l2.4 12.4a1.6 1.6 0 0 0 1.6 1.3h8.8a1.6 1.6 0 0 0 1.6-1.3L22 7H6"/></svg>
      <p>Keranjang Anda masih kosong.<br>Jelajahi menu dan temukan hidangan favorit.</p></div>`;
    $("#cartFoot").innerHTML = "";
    return;
  }
  wrap.innerHTML = lines.map(l=>`
    <div class="cart-line">
      <img src="${l.img}" alt="${l.name}">
      <div>
        <b>${l.name}</b>
        <span class="mini-price">${rupiah(l.price)}</span>
        <div class="qty-ctrl">
          <button data-qty="${l.id}|-1" aria-label="Kurangi jumlah">−</button>
          <span>${l.qty}</span>
          <button data-qty="${l.id}|1" aria-label="Tambah jumlah">+</button>
        </div>
      </div>
      <div style="text-align:right">
        <b>${rupiah(l.price*l.qty)}</b><br>
        <button class="line-remove" data-remove="${l.id}">Hapus</button>
      </div>
    </div>`).join("");
  const sub = cartSubtotal();
  $("#cartFoot").innerHTML = `
    <div class="totals-row"><span>Subtotal</span><b>${rupiah(sub)}</b></div>
    <div class="totals-row" style="font-size:.78rem;color:var(--muted)"><span>Ongkir & PPN dihitung di halaman checkout</span><span></span></div>
    <button class="btn btn-primary" style="width:100%;margin-top:.8rem" data-goto-checkout>Lanjut ke Checkout</button>`;
}

/* ---------- Testimonials carousel ---------- */
let testiIndex = 0;
function renderTestimonials(){
  $("#testiTrack").innerHTML = TESTIMONIALS.map(t=>`
    <article class="testi-card">
      <div class="testi-stars">${"★".repeat(t.rating)}${"☆".repeat(5-t.rating)}</div>
      <p>“${t.text}”</p>
      <div class="testi-who">
        <div class="testi-avatar">${t.name.split(" ").map(w=>w[0]).slice(0,2).join("")}</div>
        <div><b>${t.name}</b><span>${t.origin} · Ulasan contoh (demo)</span></div>
      </div>
    </article>`).join("");
  moveTesti();
}
function visibleCards(){ const w=window.innerWidth; return w<=768?1:(w<=1024?2:3); }
function moveTesti(){
  const cards = $$("#testiTrack .testi-card");
  const max = Math.max(0, cards.length - visibleCards());
  testiIndex = Math.min(testiIndex, max);
  const gap = 24;
  const step = (cards[0] ? cards[0].offsetWidth + gap : 0);
  $("#testiTrack").style.transform = `translateX(-${testiIndex*step}px)`;
}

/* ---------- Promo bar (admin-configurable) ---------- */
function renderPromoBar(){
  $("#promoBar")?.remove();
  const b = getBanner();
  if(!b.enabled) return;
  const bar = document.createElement("div");
  bar.id = "promoBar";
  bar.style.cssText = "background:#151515;color:#E7CFA0;text-align:center;padding:.55rem 2.4rem;font-size:.82rem;position:relative;z-index:85";
  bar.innerHTML = `<span>${b.text}</span><button id="promoClose" style="position:absolute;right:1rem;top:50%;transform:translateY(-50%);color:#E7CFA0;font-size:1rem" aria-label="Tutup promo">&times;</button>`;
  document.body.prepend(bar);
  $("#promoClose").onclick = ()=>{ bar.remove(); };
}
/* ============================================================
   FLOW — reservation, checkout/order, tracking, admin
   ============================================================ */

/* ---------------- Reservations ---------------- */
let selTime = null;
function renderReservation(){
  const dateInput = $("#rvDate");
  dateInput.min = todayStr();
  $("#preorderGrid").innerHTML = allEffectiveProducts().filter(p=>p.available!==false).map(p=>`
    <label><input type="checkbox" name="preorder" value="${p.id}"> <span>${p.name} · ${rupiah(p.price)}</span></label>`).join("");
  renderMyReservations();
}
function renderSlots(){
  const date = $("#rvDate").value, area = document.querySelector('input[name="area"]:checked')?.value;
  const grid = $("#slotGrid");
  if(!date || !area){ grid.innerHTML = `<p class="form-note">Pilih tanggal dan area tempat duduk terlebih dahulu.</p>`; $("#slotNote").textContent=""; return; }
  grid.innerHTML = SLOT_TIMES.map(t=>{
    const occ = slotOccupied(date,t,area);
    const full = occ >= RESV_CAPACITY[area];
    return `<button type="button" class="slot-btn ${selTime===t?"selected":""}" data-slot="${t}" ${full?"disabled":""}>${t}</button>`;
  }).join("");
  $("#slotNote").textContent = fullNote(area);
}
function fullNote(area){
  const labels={lesehan:"Area Lesehan",reguler:"Area Meja Reguler",vip:"Area VIP / Keluarga"};
  return `Kapasitas demo: ${RESV_CAPACITY[area]} meja per slot untuk ${labels[area]}. Slot yang penuh dinonaktifkan.`;
}
function submitReservation(e){
  e.preventDefault();
  const date=$("#rvDate").value, area=document.querySelector('input[name="area"]:checked')?.value,
        guests=$("#rvGuests").value, name=$("#rvName").value.trim(), phone=$("#rvPhone").value.trim(),
        notes=$("#rvNotes").value.trim();
  const preorder = $$('input[name="preorder"]:checked').map(i=>i.value);
  let err="";
  if(!date) err="Tanggal reservasi wajib diisi.";
  else if(date < todayStr()) err="Tanggal tidak boleh di masa lalu.";
  if(!selTime) err="Silakan pilih waktu reservasi.";
  if(!area) err="Silakan pilih area tempat duduk.";
  if(!guests) err="Jumlah tamu wajib dipilih.";
  if(name.length<3) err="Nama minimal 3 karakter.";
  if(!/^08\d{8,12}$/.test(phone.replace(/\s/g,""))) err="Nomor WhatsApp tidak valid (contoh: 0812xxxxxxxx).";
  if(err){ toast(err); return; }
  const id = genId("RSV");
  const rec = {id,date,time:selTime,area,guests,name,phone,notes,preorder,status:"menunggu",createdAt:new Date().toISOString()};
  saveReservation(rec);
  e.target.reset(); selTime=null; renderSlots(); renderMyReservations();
  $("#resvLookupResult").innerHTML = resvCard(rec);
  toast("Reservasi dibuat — menunggu konfirmasi.","good");
}
const areaLabel = a => ({lesehan:"Area Lesehan",reguler:"Area Meja Reguler",vip:"Area VIP / Keluarga"}[a]||a);
function resvCard(r){
  const st = RESV_STATUS[r.status]||RESV_STATUS.menunggu;
  return `<div class="result-wrap" style="padding:1rem 0">
    <span class="badge ${st.cls}">${st.label}</span>
    <h3 style="margin:.8rem 0 .3rem">Kode Reservasi</h3>
    <div class="order-id">${r.id}</div>
    <p class="form-note">${fmtDT(r.createdAt)} · ${areaLabel(r.area)} · ${r.guests}</p>
    <p style="margin-top:.8rem">${r.date} pukul ${r.time} atas nama <b>${r.name}</b> (${r.phone})</p>
    ${r.notes?`<p class="form-note" style="margin-top:.5rem">Catatan: ${r.notes}</p>`:""}
    ${r.preorder?.length?`<p class="form-note">Pre-order: ${r.preorder.map(id=>effectiveProduct(id)?.name).filter(Boolean).join(", ")}</p>`:""}
  </div>`;
}
function renderMyReservations(){
  const arr = listReservations().slice(0,6);
  $("#myReservList").innerHTML = arr.length ? arr.map(r=>{
    const st=RESV_STATUS[r.status];
    return `<div class="mini-item"><b>${r.id}</b>${r.date} · ${r.time} · ${areaLabel(r.area)}<br><span class="badge ${st.cls}">${st.label}</span></div>`;
  }).join("") : `<p class="form-note">Belum ada reservasi tersimpan di perangkat ini.</p>`;
}
function lookupReservation(id){
  const r = listReservations().find(x=>x.id===id.trim().toUpperCase());
  $("#resvLookupResult").innerHTML = r ? resvCard(r) : `<p class="form-note">Reservasi "${id}" tidak ditemukan. Periksa kembali kode RSV- Anda.</p>`;
}

/* ---------------- Checkout / order ---------------- */
let coStep = "cart";
function coTotals(){
  const method = $("#coMethod").value || "delivery";
  const zone = $("#coZone").value || "near";
  const subtotal = cartSubtotal();
  const fee = deliveryFee(method, zone);
  const tax = calcTax(subtotal);
  return {subtotal, fee, tax, total: subtotal+fee+tax};
}
function renderCheckout(){
  const lines = cartLines();
  const cartPanel = $("#coCartPanel");
  if(!lines.length){
    cartPanel.innerHTML = `<h2>Keranjang Kosong</h2>
      <p class="form-note" style="margin-bottom:1.2rem">Belum ada hidangan di keranjang. Jelajahi menu untuk memilih hidangan favorit Anda.</p>
      <a href="#/menu" class="btn btn-primary">Lihat Menu</a>`;
    $("#coSummaryPanel").innerHTML = "";
    return;
  }
  cartPanel.innerHTML = `<h2>Keranjang Pesanan</h2>
    ${lines.map(l=>`<div class="cart-line">
      <img src="${l.img}" alt="${l.name}">
      <div><b>${l.name}</b><span class="mini-price">${rupiah(l.price)}</span>
        <div class="qty-ctrl">
          <button data-qty="${l.id}|-1">−</button><span>${l.qty}</span><button data-qty="${l.id}|1">+</button>
        </div></div>
      <div style="text-align:right"><b>${rupiah(l.price*l.qty)}</b><br><button class="line-remove" data-remove="${l.id}">Hapus</button></div>
    </div>`).join("")}
    <div style="display:flex;gap:1rem;margin-top:1.4rem"><button class="btn btn-primary" id="coGoForm">Lengkapi Data Pengiriman</button>
    <a href="#/menu" class="btn btn-outline-dark">Tambah Hidangan</a></div>`;
  renderSummary();
  $("#coGoForm").onclick = ()=>{ coStep="form"; syncCoStep(); };
  $("#coNote").value = getCart().note || "";
}
function renderSummary(){
  const t = coTotals();
  $("#coSummaryPanel").innerHTML = `<div class="side-card"><h3>Ringkasan Biaya</h3>
    <div class="totals-row"><span>Subtotal</span><b>${rupiah(t.subtotal)}</b></div>
    <div class="totals-row"><span>Ongkos kirim</span><b>${t.fee?rupiah(t.fee):"Gratis (ambil sendiri)"}</b></div>
    <div class="totals-row"><span>Pajak PPN 11% (demo)</span><b>${rupiah(t.tax)}</b></div>
    <div class="totals-row grand"><span>Total</span><span>${rupiah(t.total)}</span></div>
    <p class="form-note" style="margin-top:.8rem">Perhitungan pajak dan ongkir bersifat ilustrasi demo; harga final dikonfirmasi saat gateway dan logika restoran terhubung.</p>
  </div>`;
}
function syncCoStep(){
  $$("#coSteps .step").forEach(s=>{
    const map={cart:1,form:2,pay:3,result:4}; s.classList.toggle("active", map[coStep]===Number(s.dataset.step));
  });
  $("#coCartPanel").hidden = coStep!=="cart";
  $("#coSummaryPanel").hidden = coStep!=="cart";
  $("#coFormPanel").hidden = coStep!=="form";
  $("#coPayPanel").hidden = coStep!=="pay";
  $("#coResultPanel").hidden = coStep!=="result";
  if(coStep==="cart") renderCheckout();
  if(coStep==="form") renderSummary();
}
function buildTimeOptions(){
  const slots=["11.00–13.00","13.00–15.00","15.00–17.00","17.00–19.00","19.00–21.00"];
  $("#coTime").innerHTML = `<option value="">Pilih waktu</option>` +
    slots.map(s=>`<option value="Hari ini, ${s}">Hari ini, ${s} WIB</option>`).join("") +
    slots.map(s=>`<option value="Besok, ${s}">Besok, ${s} WIB</option>`).join("");
}
function validateCheckoutForm(){
  const name=$("#coName").value.trim(), phone=$("#coPhone").value.trim(),
        method=$("#coMethod").value, address=$("#coAddress").value.trim(), time=$("#coTime").value;
  if(name.length<3){ toast("Nama penerima wajib diisi (minimal 3 karakter)."); return false; }
  if(!/^08\d{8,12}$/.test(phone.replace(/\s/g,""))){ toast("Nomor WhatsApp tidak valid."); return false; }
  if(!method){ toast("Pilih metode pengambilan."); return false; }
  if(method==="delivery" && address.length<8){ toast("Alamat pengiriman wajib diisi lengkap."); return false; }
  if(!time){ toast("Pilih waktu pengantaran atau penjemputan."); return false; }
  return true;
}
function submitOrder(){
  if(!cartLines().length){ toast("Keranjang kosong."); return; }
  if(!validateCheckoutForm()) return;
  const t = coTotals();
  const pay = document.querySelector('input[name="pay"]:checked')?.value || "qris";
  const order = {
    id: genId("AU"),
    customer: $("#coName").value.trim(), phone: $("#coPhone").value.trim(),
    method: $("#coMethod").value, zone: $("#coZone").value, address: $("#coAddress").value.trim(),
    time: $("#coTime").value, note: $("#coNote").value.trim(),
    items: cartLines().map(l=>({id:l.id,name:l.name,price:l.price,qty:l.qty,img:l.img})),
    subtotal:t.subtotal, fee:t.fee, tax:t.tax, total:t.total,
    pay, payStatus:"menunggu", status:"diterima",
    timestamps:{diterima:new Date().toISOString()}, createdAt:new Date().toISOString()
  };
  saveOrder(order); clearCart(); refreshCartUI();
  $("#coNote").value = "";
  $("#coResult").innerHTML = `
    <div class="result-wrap">
      <div class="ok-icon"><svg width="34" height="34" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M4 12l5 5L20 7"/></svg></div>
      <h2>Pesanan Dibuat (Mode Demo)</h2>
      <p class="form-note">Belum ada pembayaran sungguhan. Status pembayaran menunggu konfirmasi admin/gateway.</p>
      <h3 style="margin-top:1rem">Kode Pesanan</h3>
      <div class="order-id">${order.id}</div>
      <p>Total <b>${rupiah(order.total)}</b> · ${order.method==="pickup"?"Ambil Sendiri":"Antar Kurir"} · ${order.time}</p>
      <p class="form-note" style="margin-top:.8rem">Simpan kode ini untuk melacak pesanan di menu <b>Lacak Pesanan</b>.</p>
    </div>`;
  coStep="result"; syncCoStep();
  toast("Pesanan berhasil dicatat (demo).","good");
}

/* ---------------- Tracking ---------------- */
function renderTrackingStub(){ /* panels filled on lookup */ }
function renderOrderTimeline(o){
  const idx = ORDER_STAGES.findIndex(s=>s.key===o.status);
  return `<div class="timeline">
    <div style="display:flex;justify-content:space-between;gap:1rem;flex-wrap:wrap;margin-bottom:1.4rem">
      <div><b style="font-size:1.1rem">${o.id}</b><div class="form-note">${o.customer} · ${o.method==="pickup"?"Ambil Sendiri":"Antar Kurir"} · ${o.time}</div></div>
      <span class="badge ${o.payStatus==="dibayar"?"green":"gold"}">${o.payStatus==="dibayar"?"Pembayaran Dibayar":"Menunggu Pembayaran (demo)"}</span>
    </div>
    ${ORDER_STAGES.map((s,i)=>{
      const done = i<idx, current = i===idx;
      const ts = o.timestamps?.[s.key];
      return `<div class="tl-item ${done?"done":""} ${current?"current":""}">
        <div class="tl-dot">${done?'<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4"><path d="M4 12l5 5L20 7"/></svg>':i+1}</div>
        <div class="tl-body"><b>${s.label}</b><span>${s.desc}${ts?` · ${fmtDT(ts)}`:""}</span></div>
      </div>`;
    }).join("")}
    <h3 style="margin:1.2rem 0 .6rem">Rincian Item</h3>
    ${o.items.map(it=>`<div class="totals-row"><span>${it.qty}× ${it.name}</span><b>${rupiah(it.price*it.qty)}</b></div>`).join("")}
    <div class="totals-row grand"><span>Total</span><span>${rupiah(o.total)}</span></div>
  </div>`;
}
function doTrack(){
  const q = $("#trackInput").value.trim();
  const out = $("#trackResult");
  if(!q){ toast("Masukkan kode pesanan atau reservasi terlebih dahulu."); return; }
  if(q.toUpperCase().startsWith("AU")){
    const o = listOrders().find(x=>x.id===q.toUpperCase());
    out.innerHTML = o ? renderOrderTimeline(o) : `<p class="form-note">Pesanan "${q}" tidak ditemukan. Periksa kembali kode AU- Anda.</p>`;
  } else if(q.toUpperCase().startsWith("RSV")){
    const r = listReservations().find(x=>x.id===q.toUpperCase());
    out.innerHTML = r ? resvCard(r) : `<p class="form-note">Reservasi "${q}" tidak ditemukan.</p>`;
  } else {
    out.innerHTML = `<p class="form-note">Kode harus diawali AU- (pesanan) atau RSV- (reservasi).</p>`;
  }
}

/* ---------------- Admin ---------------- */
function adminLoggedIn(){ return load(DB.admin,false); }
function renderAdmin(){
  if(location.hash.includes("autologin")){ save(DB.admin,true); } // demo preview shortcut
  const logged = adminLoggedIn();
  $("#adminLoginWrap").hidden = logged;
  $("#adminDash").hidden = !logged;
  if(logged) renderPane(currentAdminPane||"ringkasan");
}
let currentAdminPane = "ringkasan";
function renderPane(name){
  currentAdminPane = name;
  $$(".admin-pane").forEach(p=>p.hidden = p.dataset.pane!==name);
  $$(".admin-tabs .menu-tab").forEach(b=>b.classList.toggle("active", b.dataset.atab===name));
  if(name==="ringkasan") renderRingkasan();
  if(name==="menu") renderAdminMenu();
  if(name==="reservasi") renderAdminReservasi();
  if(name==="pesanan") renderAdminOrders();
  if(name==="banner") renderAdminBanner();
  if(name==="backend") renderAdminBackend();
}
let salesChart = null;
function renderRingkasan(){
  const orders = listOrders(), resvs = listReservations();
  const revenue = orders.reduce((a,o)=>a + (o.payStatus==="dibayar"?o.total:0),0);
  const pendingResv = resvs.filter(r=>r.status==="menunggu").length;
  const activeProducts = allEffectiveProducts().filter(p=>p.available!==false).length;
  const today = todayStr();
  const weekStart = new Date(Date.now()-6*864e5).toISOString().slice(0,10);
  const monthKey = today.slice(0,7);
  const sum = f => orders.filter(f).reduce((a,o)=>a+o.total,0);
  const todaySum = sum(o=>o.createdAt?.slice(0,10)===today);
  const weekSum = sum(o=>(o.createdAt||"")>=weekStart);
  const monthSum = sum(o=>(o.createdAt||"").slice(0,7)===monthKey);
  $("#paneRingkasan").innerHTML = `
    <div class="stat-grid">
      <div class="stat-card"><b>${orders.length}</b><span>Total Pesanan</span></div>
      <div class="stat-card"><b>${rupiah(revenue)}</b><span>Nilai Tercatat (dibayar, demo)</span></div>
      <div class="stat-card"><b>${pendingResv}</b><span>Reservasi Menunggu</span></div>
      <div class="stat-card"><b>${activeProducts}</b><span>Produk Aktif</span></div>
    </div>
    <div class="adv-grid" style="grid-template-columns:repeat(3,1fr);margin-bottom:1.6rem">
      <div class="stat-card"><b>${rupiah(todaySum)}</b><span>Penjualan Hari Ini</span></div>
      <div class="stat-card"><b>${rupiah(weekSum)}</b><span>Penjualan 7 Hari Terakhir</span></div>
      <div class="stat-card"><b>${rupiah(monthSum)}</b><span>Penjualan Bulan Berjalan</span></div>
    </div>
    <div class="chart-box" id="salesChart"></div>
    <div class="demo-banner">Grafik dan angka di atas berasal dari data demo lokal. Pada produksi, halaman ini membaca tabel Supabase melalui RLS role admin.</div>`;
  if(window.echarts && $("#salesChart")){
    const days=[]; for(let i=6;i>=0;i--){ const d=new Date(); d.setDate(d.getDate()-i); days.push(d.toISOString().slice(0,10)); }
    const data = days.map(d=>orders.filter(o=>o.createdAt?.slice(0,10)===d).reduce((a,o)=>a+o.total,0));
    if(salesChart){ salesChart.dispose(); }
    salesChart = echarts.init($("#salesChart"));
    salesChart.setOption({
      grid:{left:48,right:16,top:28,bottom:28},
      tooltip:{trigger:"axis"},
      xAxis:{type:"category",data:days.map(d=>d.slice(5)),axisLabel:{fontSize:11}},
      yAxis:{type:"value",axisLabel:{formatter:v=>v/1000+"k"}},
      series:[{type:"bar",data:data,itemStyle:{color:"#A81720",borderRadius:[6,6,0,0]},barWidth:"46%"}]
    });
    if(!window.__salesRsBound){ window.__salesRsBound=true; window.addEventListener("resize",()=>{ if(salesChart) salesChart.resize(); }); }
  }
}
function renderAdminMenu(){
  const rows = allEffectiveProducts().map(p=>`
    <tr>
      <td><img src="${p.img}" alt="${p.name}"></td>
      <td><b>${p.name}</b><br><span class="form-note">${CATEGORIES[p.cat].label}</span></td>
      <td><input type="number" data-price="${p.id}" value="${p.price}" min="0" step="1000"></td>
      <td><label class="switch"><input type="checkbox" data-avail="${p.id}" ${p.available!==false?"checked":""}> Aktif</label></td>
      <td><button class="btn btn-outline-dark btn-sm" data-save-price="${p.id}">Simpan</button></td>
    </tr>`).join("");
  $("#paneMenu").innerHTML = `
    <div class="demo-banner">Ubah harga dan status ketersediaan. Gambar produk baru diunggah via FileReader pada demo; produksi memakai Supabase Storage.</div>
    <div style="overflow-x:auto"><table class="admin-table"><thead><tr><th>Gambar</th><th>Produk</th><th>Harga (Rp)</th><th>Status</th><th>Aksi</th></tr></thead><tbody>${rows}</tbody></table></div>
    <h3 style="margin:1.6rem 0 .8rem">Tambah Produk</h3>
    <form class="panel-form" id="addProductForm" style="border:none;padding:0;background:transparent">
      <div class="form-grid">
        <div class="form-field"><label>Nama</label><input id="npName" required></div>
        <div class="form-field"><label>Harga (Rp)</label><input id="npPrice" type="number" min="0" required></div>
        <div class="form-field"><label>Kategori</label><select id="npCat"><option value="personal">Menu Personal</option><option value="share">Nampan / Sharing</option><option value="extras">Pelengkap & Minuman</option></select></div>
        <div class="form-field"><label>Foto Produk</label><input id="npImg" type="file" accept="image/*"></div>
        <div class="form-field full"><label>Deskripsi</label><textarea id="npDesc" rows="2"></textarea></div>
      </div>
      <button class="btn btn-primary btn-sm" style="margin-top:1rem" type="submit">Tambah Produk</button>
    </form>`;
  $$("#paneMenu [data-save-price]").forEach(b=>b.onclick=()=>{
    const id=b.dataset.savePrice, price=Number($(`[data-price="${id}"]`).value);
    if(price>0){ saveOverride(id,{price}); toast("Harga produk diperbarui.","good"); renderAdminMenu(); }
  });
  $$("#paneMenu [data-avail]").forEach(c=>c.onchange=()=>{ saveOverride(c.dataset.avail,{available:c.checked}); renderHomeMenu(); });
  $("#addProductForm").onsubmit = e=>{
    e.preventDefault();
    const file=$("#npImg").files[0];
    const reader=new FileReader();
    reader.onload=()=>{
      const id="custom-"+Date.now();
      saveOverride(id,{name:$("#npName").value.trim(),price:Number($("#npPrice").value),cat:$("#npCat").value,
        desc:$("#npDesc").value.trim()||"Produk tambahan.",img:reader.result,available:true,custom:true});
      toast("Produk ditambahkan (demo lokal).","good"); renderAdminMenu(); renderHomeMenu();
    };
    if(file) reader.readAsDataURL(file); else toast("Pilih foto produk terlebih dahulu.");
  };
}
function renderAdminReservasi(){
  const arr = listReservations();
  $("#paneReservasi").innerHTML = `
    <div class="demo-banner">Kapasitas slot demo: Area Lesehan 2 meja, Meja Reguler 2 meja, VIP / Keluarga 1 meja per slot. Slot penuh otomatis dinonaktifkan di formulir pelanggan.</div>` +
  (arr.length ? `<table class="admin-table"><thead><tr><th>Kode</th><th>Pelanggan</th><th>Waktu</th><th>Area / Tamu</th><th>Status</th><th>Aksi</th></tr></thead><tbody>
    ${arr.map(r=>`<tr>
      <td><b>${r.id}</b></td>
      <td>${r.name}<br><span class="form-note">${r.phone}</span></td>
      <td>${r.date} · ${r.time}</td>
      <td>${areaLabel(r.area)} · ${r.guests}</td>
      <td><span class="badge ${RESV_STATUS[r.status].cls}">${RESV_STATUS[r.status].label}</span></td>
      <td>${r.status==="menunggu"?`<button class="btn btn-primary btn-sm" data-rv-ok="${r.id}">Konfirmasi</button>
        <button class="btn btn-outline-dark btn-sm" data-rv-no="${r.id}">Tolak</button>`:"<span class=form-note>Selesai ditangani</span>"}</td>
    </tr>`).join("")}</tbody></table>`
  : `<p class="empty-state">Belum ada reservasi.</p>`);
  $$("#paneReservasi [data-rv-ok]").forEach(b=>b.onclick=()=>{ mutateReservation(b.dataset.rvOk,{status:"dikonfirmasi"}); renderAdminReservasi(); renderMyReservations(); });
  $$("#paneReservasi [data-rv-no]").forEach(b=>b.onclick=()=>{ mutateReservation(b.dataset.rvNo,{status:"ditolak"}); renderAdminReservasi(); renderMyReservations(); });
}
function renderAdminOrders(){
  const arr = listOrders();
  $("#panePesanan").innerHTML = arr.length ? arr.map(o=>`
    <div class="side-card" style="margin-bottom:1rem">
      <div style="display:flex;justify-content:space-between;gap:1rem;flex-wrap:wrap">
        <div><b>${o.id}</b><div class="form-note">${o.customer} · ${o.phone} · ${o.method==="pickup"?"Ambil Sendiri":"Antar Kurir"} · ${o.time}</div></div>
        <div style="text-align:right"><b>${rupiah(o.total)}</b><br>
          <span class="badge ${o.payStatus==="dibayar"?"green":"gold"}">${o.payStatus==="dibayar"?"Dibayar":"Menunggu Bayar"}</span></div>
      </div>
      <div style="margin:.8rem 0" class="form-note">${o.items.map(i=>`${i.qty}× ${i.name}`).join(" · ")}</div>
      <div style="display:flex;gap:.8rem;flex-wrap:wrap;align-items:center">
        <label class="form-note">Status:
          <select data-ostatus="${o.id}">${ORDER_STAGES.map(s=>`<option value="${s.key}" ${o.status===s.key?"selected":""}>${s.label}</option>`).join("")}</select>
        </label>
        ${o.payStatus!=="dibayar"?`<button class="btn btn-outline-dark btn-sm" data-payok="${o.id}">Tandai Dibayar (demo)</button>`:""}
      </div>
    </div>`).join("") : `<p class="empty-state">Belum ada pesanan.</p>`;
  $$("#panePesanan [data-ostatus]").forEach(s=>s.onchange=()=>{
    const o = listOrders().find(x=>x.id===s.dataset.ostatus);
    const ts = {...(o.timestamps||{}), [s.value]:new Date().toISOString()};
    mutateOrder(s.dataset.ostatus,{status:s.value,timestamps:ts});
    toast("Status pesanan diperbarui.","good");
  });
  $$("#panePesanan [data-payok]").forEach(b=>b.onclick=()=>{ mutateOrder(b.dataset.payOk,{payStatus:"dibayar"}); renderAdminOrders(); });
}
function renderAdminBanner(){
  const b = getBanner();
  $("#paneBanner").innerHTML = `<form class="panel-form" style="border:none;padding:0;background:transparent">
    <label class="switch" style="margin-bottom:1rem"><input type="checkbox" id="bnEnabled" ${b.enabled?"checked":""}> Tampilkan banner promo di beranda</label>
    <div class="form-field"><label>Teks Banner</label><textarea id="bnText" rows="3">${b.text}</textarea></div>
    <button class="btn btn-primary btn-sm" style="margin-top:1rem" id="bnSave">Simpan Banner</button>
  </form>`;
  $("#bnSave").onclick=()=>{ save(DB.banner,{enabled:$("#bnEnabled").checked,text:$("#bnText").value.trim()}); renderPromoBar(); toast("Banner diperbarui.","good"); };
}
function renderAdminBackend(){
  $("#paneBackend").innerHTML = `
  <div class="demo-banner">Arsitektur berikut adalah target produksi. Saat ini seluruh fungsi berjalan di localStorage demo; ganti fungsi pada blok STORE dengan pemanggilan Supabase di bawah.</div>
  <h3 style="margin-bottom:.8rem">Skema Tabel PostgreSQL (Supabase)</h3>
  <table class="doc-table"><thead><tr><th>Tabel</th><th>Kolom utama</th><th>RLS / Catatan</th></tr></thead><tbody>
  <tr><td>users</td><td>id (FK auth.users), full_name, phone, role: customer | admin</td><td>Pelanggan hanya membaca/menulis baris miliknya; admin membaca semua.</td></tr>
  <tr><td>categories</td><td>id, slug, label, sort</td><td>Publik dibaca; admin menulis.</td></tr>
  <tr><td>products</td><td>id, name, category_id, price, image_url, description, available</td><td>Publik baca (available=true); admin tulis penuh.</td></tr>
  <tr><td>reservations</td><td>id, user_id, date, time, area, guests, name, phone, notes, preorder_items jsonb, status, created_at</td><td>Unique (date,time,area) untuk status aktif mencegah double booking; admin kelola status.</td></tr>
  <tr><td>orders</td><td>id, customer_name, phone, method, zone, address, delivery_time, note, status, pay_method, pay_status, total, created_at</td><td>Pelanggan membuat pesanan; hanya admin mengubah status.</td></tr>
  <tr><td>order_items</td><td>order_id, product_id, qty, unit_price</td><td>Kunci asing ke orders & products; baca mengikuti induknya.</td></tr>
  <tr><td>payments</td><td>id, order_id, provider, amount, status, paid_at, payload jsonb</td><td>Diisi oleh webhook gateway (server-side); frontend tidak pernah menyimpan secret.</td></tr>
  <tr><td>tables</td><td>id, area, label, capacity</td><td>Acuan kapasitas slot reservasi.</td></tr>
  <tr><td>promotions</td><td>id, title, text, enabled, starts_at, ends_at</td><td>Publik baca yang enabled; admin tulis.</td></tr>
  </tbody></table>
  <h3 style="margin:1.4rem 0 .8rem">Adapter Supabase (ganti isi fungsi STORE)</h3>
  <div class="doc-block"><pre>
// Environment variables (never expose service-role key in frontend)
const SUPABASE_URL = import.meta.env.VITE_SUPABASE_URL;
const SUPABASE_ANON = import.meta.env.VITE_SUPABASE_ANON_KEY;
// import { createClient } from "@supabase/supabase-js";
// const sb = createClient(SUPABASE_URL, SUPABASE_ANON);

// Example: public product list (RLS: select where available = true)
// const { data: products } = await sb.from("products")
//   .select("*, categories(slug,label)").eq("available", true);

// Example: create reservation with double-booking guard
// const { error } = await sb.from("reservations").insert({
//   date, time, area, guests, name, phone, notes, preorder_items
// });
// Unique constraint (date,time,area) on active rows rejects duplicates.

// Example: order status (admin only via RLS using auth.jwt() -> role)
// await sb.from("orders").update({ status }).eq("id", orderId);

// Auth: sb.auth.signInWithPassword({ email, password });
// Storage: sb.storage.from("product-images").upload(path, file);
// Payments: server edge function verifies gateway webhook -> payments table.
  </pre></div>`;
}
/* ============================================================
   BOOT — event bindings & initialization
   ============================================================ */
function bindEvents(){
  /* Header scroll state */
  const onScroll = ()=> $("#siteHeader").classList.toggle("scrolled", window.scrollY>40 || currentRoute!=="home");
  window.addEventListener("scroll", onScroll);

  /* Mobile menu */
  $("#hamburger").addEventListener("click", ()=>{
    const m=$("#mobileMenu"); m.classList.toggle("open");
    $("#hamburger").setAttribute("aria-expanded", m.classList.contains("open"));
  });

  /* Cart drawer */
  $("#cartOpenBtn").addEventListener("click", openDrawer);
  $("#cartCloseBtn").addEventListener("click", closeDrawer);
  $("#drawerOverlay").addEventListener("click", closeDrawer);

  /* Delegated clicks (dynamic content) */
  document.addEventListener("click", e=>{
    const add = e.target.closest("[data-add]");
    if(add){ addToCart(add.dataset.add, modalQty||1); modalQty=1; closeModal(); return; }
    const mq = e.target.closest("[data-modal-qty]");
    if(mq){ modalQty=Math.max(1, modalQty + Number(mq.dataset.modalQty)); $("#modalQty").textContent=modalQty; return; }
    const det = e.target.closest("[data-detail]");
    if(det){ openProduct(det.dataset.detail); return; }
    const qty = e.target.closest("[data-qty]");
    if(qty){ const [id,d]=qty.dataset.qty.split("|"); const c=getCart(); const cur=c.items[id]||0; setQty(id, cur+Number(d)); return; }
    const rem = e.target.closest("[data-remove]");
    if(rem){ removeLine(rem.dataset.remove); toast("Item dihapus dari keranjang."); return; }
    if(e.target.closest("[data-goto-checkout]")){ closeDrawer(); location.hash="#/checkout"; return; }
    if(e.target.closest("[data-close-modal]")){ closeModal(); return; }
    const htab = e.target.closest("#homeMenuTabs .menu-tab");
    if(htab){ $$("#homeMenuTabs .menu-tab").forEach(b=>b.classList.remove("active")); htab.classList.add("active"); homeFilter=htab.dataset.filter; renderHomeMenu(); return; }
    const ctab = e.target.closest("#catalogTabs .menu-tab");
    if(ctab){ $$("#catalogTabs .menu-tab").forEach(b=>b.classList.remove("active")); ctab.classList.add("active"); catFilter=ctab.dataset.filter; renderCatalog(); return; }
    const atab = e.target.closest(".admin-tabs .menu-tab");
    if(atab){ renderPane(atab.dataset.atab); return; }
    const st = e.target.closest(".slot-btn");
    if(st){ selTime=st.dataset.slot; renderSlots(); return; }
  });

  /* Catalog search */
  $("#catalogSearch").addEventListener("input", e=>{ catQuery=e.target.value.trim().toLowerCase(); renderCatalog(); });

  /* Modal backdrop + Escape */
  $("#productModalOverlay").addEventListener("click", e=>{ if(e.target===$("#productModalOverlay")) closeModal(); });
  document.addEventListener("keydown", e=>{
    if(e.key==="Escape"){ closeModal(); closeDrawer(); }
  });

  /* Contact form (demo) */
  $("#contactForm").addEventListener("submit", e=>{
    e.preventDefault();
    const name=$("#cfName").value.trim(), phone=$("#cfPhone").value.trim(), msg=$("#cfMsg").value.trim();
    if(name.length<3 || !/^08\d{8,12}$/.test(phone.replace(/\s/g,"")) || msg.length<5){ toast("Lengkapi nama, WhatsApp valid, dan pesan."); return; }
    e.target.reset(); toast("Pesan demo tersimpan di perangkat ini.","good");
  });

  /* Reservation form */
  $("#resvForm").addEventListener("submit", submitReservation);
  $("#rvDate").addEventListener("change", renderSlots);
  document.querySelectorAll('input[name="area"]').forEach(r=>r.addEventListener("change", renderSlots));
  $("#resvLookupBtn").addEventListener("click", ()=>lookupReservation($("#resvLookup").value));
  $("#resvLookup").addEventListener("keydown", e=>{ if(e.key==="Enter"){ e.preventDefault(); lookupReservation(e.target.value); }});

  /* Checkout flow */
  $("#coBackToCart").addEventListener("click", ()=>{ coStep="cart"; syncCoStep(); });
  $("#coToPayment").addEventListener("click", ()=>{
    if(!validateCheckoutForm()) return;
    coStep="pay"; renderReview(); syncCoStep();
  });
  $("#coBackToForm").addEventListener("click", ()=>{ coStep="form"; syncCoStep(); });
  $("#coMethod").addEventListener("change", renderSummary);
  $("#coZone").addEventListener("change", renderSummary);
  $("#coSubmit").addEventListener("click", submitOrder);

  /* Tracking */
  $("#trackBtn").addEventListener("click", doTrack);
  $("#trackInput").addEventListener("keydown", e=>{ if(e.key==="Enter"){ e.preventDefault(); doTrack(); }});
  document.querySelectorAll(".track-tabs .menu-tab").forEach(b=>b.addEventListener("click",()=>{
    document.querySelectorAll(".track-tabs .menu-tab").forEach(x=>x.classList.remove("active"));
    b.classList.add("active");
    $("#trackInput").placeholder = b.dataset.track==="order" ? "Contoh: AU-20261202-AB12" : "Contoh: RSV-X7K2P9";
  }));

  /* Admin auth & tabs */
  $("#adLoginBtn").addEventListener("click", ()=>{
    const email=$("#adEmail").value.trim(), pass=$("#adPass").value;
    if(email==="admin@alubay.id" && pass==="admin123"){ save(DB.admin,true); renderAdmin(); toast("Masuk ke dashboard (demo).","good"); }
    else toast("Kredensial demo tidak cocok. Coba admin@alubay.id / admin123.");
  });
  $("#adLogoutBtn").addEventListener("click", ()=>{ save(DB.admin,false); renderAdmin(); });

  /* Testimonial nav */
  $("#testiPrev").addEventListener("click", ()=>{ testiIndex=Math.max(0,testiIndex-1); moveTesti(); });
  $("#testiNext").addEventListener("click", ()=>{
    const max=Math.max(0, $$("#testiTrack .testi-card").length - visibleCards());
    testiIndex=Math.min(max,testiIndex+1); moveTesti();
  });
  window.addEventListener("resize", moveTesti);
}

function renderReview(){
  const t=coTotals();
  $("#coReview").innerHTML = `<h3 style="margin-bottom:.7rem">Rincian Pesanan</h3>` +
    cartLines().map(l=>`<li><span>${l.qty}× ${l.name}</span><span>${rupiah(l.price*l.qty)}</span></li>`).join("") +
    `<div class="totals-row" style="margin-top:.6rem"><span>Ongkos kirim</span><b>${rupiah(t.fee)}</b></div>
     <div class="totals-row"><span>Pajak PPN 11% (demo)</span><b>${rupiah(t.tax)}</b></div>
     <div class="totals-row grand"><span>Total</span><span>${rupiah(t.total)}</span></div>`;
}

document.addEventListener("DOMContentLoaded", ()=>{
  seedDemo();
  bindEvents();
  renderPromoBar();
  renderShowcase();
  renderHomeMenu();
  renderTestimonials();
  refreshCartUI();
  buildTimeOptions();
  route();
  onScroll();
});
// Re-route if the very first hash is empty but user later uses back/forward.
window.addEventListener("hashchange", route);
</script>
</body>
</html>
