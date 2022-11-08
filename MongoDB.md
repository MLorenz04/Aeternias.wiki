# MongoDB
1. Teorie
2. Založení spojení
3. Připojení do kolekce
4. Insert dat
5. Získávání dat

## Teorie
Databázový nerelační systém, který ukládá data jako JSON soubory. Skvělá pro naší práci se světy, právy atd.
S PHP je trochu problém, ale i tak se dá zvládnout. Je potřeba nainstalovat PHP driver, library (composer require) a také je potřeba mít MongoDB server. Ten se dá stáhnout a bude fungovat jako lokální databáze.

## Založení spojení
require "./vendor/autoload.php"; - Tento soubor je nutně potřebný pro PHP, díky němu můžeme používat v PHP classy, které potřebujeme na vstup do DB

`$client = new MongoDB\Client($config["mongo_db"]);` -> config["mono_db"] je definován v config souboru, až se bude přecházet na online, tak nemusíme alespoň přepisovat všechny databáze


## Připojení do kolekce
`$collection = $client->Aeternias->users;`
Jednoduché připojení do kolekce. Aeternias je název databáze

## Insert dat

`$collection->insertOne([
   "id" => $current_id, 
   "owner_id" => $owner_id, 
]);`
Jednoduchý příkaz na insert do určité kolekce.

## Získávání dat

* Cyklus pro získání určitých údajů 
`foreach($cursor as $k => $row) {
$json = json_encode($row);
$json = json_decode($json);
echo $json -> count;
}`

## Update dat 

* Hledání v kolekci
`$cursor = $collection -> find(["username" => $nickname]);`

* Jestli je query prázdné:
`if($cursor -> isDead()) { header("location : xy")}`
