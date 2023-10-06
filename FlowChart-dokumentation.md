1.	Start
2.	Initialiser variablerne categoriesDisplayElement og productDisplayElement.
3.	Kald funktionen initApp().
    •       Inde i initApp():
       o	Kald funktionen getProductCategories().
        -	     Hvis der opstår en fejl, håndter den og log fejlen.
        -	     Hvis der opstår en fejl, håndter den og log fejlen.

    •	    Funktionen categoriesCallBack(categories):
       o	Hent elementet categoriesNav fra DOM'en.
       o	Gennemgå kategorierne og opret links for hver kategori.
        -	     Indstil event listeners til at hente produkter, når en kategori klikkes.

    •	    Funktionen fetchProductsByCategory(category):
       o	Hent produkter fra API-endepunktet baseret på den valgte kategori.
       o	Kald funktionen displayProducts(products).

    •	    Funktionen displayProducts(products):
       o	Gennemgå produkter og opret produkt-elementer.
       o	Håndter tilføjelse af produkter til indkøbskurven.

    •	    Funktionen addToCart(product, quantityToAdd):
       o	Tilføj produkter til indkøbskurven.
       o	Opdater kurv-badge og visning af kurvvarer.

    •	    Funktionen updateCartDisplay():
       o	Opdater visningen af kurvvarer med produktinformation og samlet pris.

4.	Slut



