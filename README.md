# octocat.github.io
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>StyleMarket - Vinted Dark Mode</title>
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet" />
<style>
  /* Couleurs sombres inspirées Vinted */
  body {
    background-color: #121212;
    color: #e1e1e1;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    min-height: 100vh;
    margin: 0;
  }
  a {
    color: #9c88ff;
    text-decoration: none;
  }
  a:hover {
    color: #6c5ce7;
  }
  /* Navbar */
  .navbar {
    background-color: #1e1e1e;
    box-shadow: 0 2px 8px rgba(0,0,0,0.8);
  }
  .navbar-brand {
    font-weight: 700;
    color: #9c88ff !important;
  }
  .navbar-nav .nav-link {
    color: #c7c7c7;
    font-weight: 600;
    transition: color 0.3s;
  }
  .navbar-nav .nav-link:hover {
    color: #9c88ff;
  }
  /* Recherche */
  .search-bar {
    max-width: 600px;
    margin: 2rem auto 3rem;
  }
  .form-control {
    background-color: #2a2a2a;
    border: none;
    color: #e1e1e1;
  }
  .form-control::placeholder {
    color: #777;
  }
  .form-control:focus {
    background-color: #3b3b3b;
    color: #e1e1e1;
    box-shadow: none;
    border: 1px solid #9c88ff;
  }
  .btn-search {
    background-color: #9c88ff;
    border: none;
    transition: background-color 0.3s;
  }
  .btn-search:hover {
    background-color: #6c5ce7;
  }
  /* Produits */
  .product-card {
    background-color: #1e1e1e;
    border-radius: 12px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.6);
    overflow: hidden;
    transition: transform 0.25s ease, box-shadow 0.25s ease;
  }
  .product-card:hover {
    transform: translateY(-8px);
    box-shadow: 0 10px 20px rgba(156, 136, 255, 0.6);
  }
  .product-img {
    width: 100%;
    height: 260px;
    object-fit: cover;
  }
  .product-info {
    padding: 1rem;
  }
  .product-name {
    font-weight: 700;
    font-size: 1.1rem;
    margin-bottom: 0.3rem;
  }
  .product-price {
    color: #6c5ce7;
    font-weight: 700;
    font-size: 1.25rem;
    margin-bottom: 0.8rem;
  }
  .btn-buy {
    background-color: #9c88ff;
    border: none;
    width: 100%;
    font-weight: 600;
    transition: background-color 0.3s;
  }
  .btn-buy:hover {
    background-color: #6c5ce7;
  }
  /* Footer */
  footer {
    text-align: center;
    padding: 2rem 1rem;
    font-size: 0.9rem;
    color: #555;
    background-color: #121212;
    margin-top: 4rem;
  }
  /* Responsive */
  @media (max-width: 767px) {
    .search-bar {
      margin: 1rem 1rem 2rem;
    }
    .product-img {
      height: 200px;
    }
  }
</style>
</head>
<body>

<nav class="navbar navbar-expand-lg">
  <div class="container">
    <a class="navbar-brand" href="#">👗 StyleMarket</a>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navMenu" aria-controls="navMenu" aria-expanded="false" aria-label="Toggle navigation">
      <span class="navbar-toggler-icon" style="filter: invert(1);"></span>
    </button>
    <div class="collapse navbar-collapse" id="navMenu">
      <ul class="navbar-nav ms-auto">
        <li class="nav-item"><a class="nav-link" href="#">Accueil</a></li>
        <li class="nav-item"><a class="nav-link" href="#">Vendre</a></li>
        <li class="nav-item"><a class="nav-link" href="#">Connexion</a></li>
        <li class="nav-item"><a class="nav-link btn btn-outline-light ms-3 rounded" href="#">S'inscrire</a></li>
      </ul>
    </div>
  </div>
</nav>

<div class="search-bar d-flex justify-content-center">
  <input type="text" class="form-control me-2" placeholder="Rechercher : hoodie, jeans, taille M..." />
  <button class="btn btn-search">Rechercher</button>
</div>

<div class="container">
  <h2 class="mb-4 text-center">Tendances du moment</h2>
  <div class="row g-4">
    <div class="col-6 col-md-3">
      <div class="product-card">
        <img src="https://images.unsplash.com/photo-1520975922071-a0d4c00c2c5d?q=80&w=800&auto=format&fit=crop" alt="Veste en jean oversize" class="product-img" />
        <div class="product-info">
          <div class="product-name">Veste en jean oversize</div>
          <div class="product-price">35€</div>
          <button class="btn btn-buy">Voir l'article</button>
        </div>
      </div>
    </div>
    <div class="col-6 col-md-3">
      <div class="product-card">
        <img src="https://images.unsplash.com/photo-1602810318383-e386cc2a3ccf?q=80&w=800&auto=format&fit=crop" alt="Sweat à capuche noir" class="product-img" />
        <div class="product-info">
          <div class="product-name">Sweat à capuche noir</div>
          <div class="product-price">25€</div>
          <button class="btn btn-buy">Voir l'article</button>
        </div>
      </div>
    </div>
    <div class="col-6 col-md-3">
      <div class="product-card">
        <img src="https://images.unsplash.com/photo-1520974735194-9f99a16e1f78?q=80&w=800&auto=format&fit=crop" alt="Robe d'été fleurie" class="product-img" />
        <div class="product-info">
          <div class="product-name">Robe d'été fleurie</div>
          <div class="product-price">30€</div>
          <button class="btn btn-buy">Voir l'article</button>
        </div>
      </div>
    </div>
    <div class="col-6 col-md-3">
      <div class="product-card">
        <img src="https://images.unsplash.com/photo-1581089781785-603411fa81e5?q=80&w=800&auto=format&fit=crop" alt="Chaussures blanches" class="product-img" />
        <div class="product-info">
          <div class="product-name">Chaussures blanches</div>
          <div class="product-price">45€</div>
          <button class="btn btn-buy">Voir l'article</button>
        </div>
      </div>
    </div>
  </div>
</div>

<footer>
  © 2025 StyleMarket — Prototype Dark Mode<br />
  Contact : contact@stylemarket.fake
</footer>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
