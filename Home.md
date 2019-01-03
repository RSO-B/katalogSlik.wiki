# Mikrostoritev katalog slik.

## Opis
Mikrostoritev katalog slik ima možnost shranjevanja posamezne slike. Deluje v skupini z mikrostoritvama Album in Uporabniki.  

### **Za delovanje mikrostoritve je potrebna podatkovna baza:**
docker run -d --name slika -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=customer -p 5433:5432 postgres:10.5
