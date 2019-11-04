# Nakupovalni seznami
## Kratek opis aplikacije
Aplikacija 'Nakupovalni seznami' naj uporabnikom omogoča dodajanje in urejanje nakupovalnih seznamov. Vsak nakupovalni seznam je lahko deljen med več uporabniki, ki ga lahko bodisi samo pregledujejo ali pa tudi urejajo. Vsak nakupovalni seznam naj vsebuje seznam željenih artiklov. Uporabnik lahko po opravljenem nakupu obkljuka kupljene artikle, ali pa zaključi celoten nakupovalni listek. Prva mikrostoritev naj skrbi za upravljanje z nakupovalnimi listki, druga pa za dodajanje in hranjenje predlogov najpogostejših nakupov.
### Podatkovni model
The Data Model will consist of three entites - Uporabnik (User), Nakupovalni Seznam(List) and Artikel (Article).
The User can have one List of Products that where he can add or delete articles. So the relationship between the User and the List is defined as one to many : a user can have only one list of products, while the list of products can be shared among many users but can not exist without atleast one user. The realtionship between the Article entity and the List is defined as many to many : The List can contain one or more articles and an article can be included in zero or more Lists.
