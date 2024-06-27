# MongoDB Einführung und Implementierung

## Einführung in MongoDB

MongoDB ist eine NoSQL-Datenbank, die Daten in flexiblen, JSON-ähnlichen Dokumenten speichert. Diese Datenstruktur ermöglicht eine dynamische, schemalose Speicherung von Daten, was besonders für Anwendungen mit sich schnell ändernden Anforderungen nützlich ist.

### Wichtige Konzepte

- **Datenbank**: Eine Sammlung von Dokumenten. In MongoDB können mehrere Datenbanken auf einem Server existieren.
- **Sammlung (Collection)**: Eine Gruppe von Dokumenten, ähnlich einer Tabelle in einer relationalen Datenbank.
- **Dokument**: Ein Satz von Schlüssel-Wert-Paaren, ähnlich einer Zeile in einer relationalen Tabelle. Dokumente werden im BSON-Format (binäre JSON) gespeichert.
- **Schlüssel**: Der Name eines Feldes in einem Dokument.
- **Wert**: Der Wert eines Feldes in einem Dokument, das jeden BSON-Datentyp sein kann, einschließlich anderer Dokumente, Arrays und binärer Daten.

### Vorteile von MongoDB

- **Flexibles Schema**: Daten können ohne vorherige Definition eines Schemas hinzugefügt werden.
- **Horizontale Skalierbarkeit**: Unterstützt das Sharding, um große Datenmengen über mehrere Maschinen zu verteilen.
- **Hohe Leistung**: Optimiert für schnelle Lese- und Schreiboperationen.
- **Reiche Abfragefähigkeiten**: Unterstützt eine breite Palette von Abfragen, einschließlich Filtern, Sortieren und Aggregationen.

## Implementierung unserer Datenbank

Die Implementierung unserer Datenbank erfolgt durch ein Initialisierungsskript (`init.js`), das die Datenbank, Benutzer, Sammlungen und Dokumente erstellt und initialisiert. Hier ist ein Überblick über das Skript und seine Funktionen:

### Benutzer erstellen

Das Skript erstellt drei Benutzer mit unterschiedlichen Rollen:

```javascript
db.createUser({
  user: 'admin',
  pwd: 'admin',
  roles: [{ role: 'dbOwner', db: 'carrental' }]
});
db.createUser({
  user: 'webserver',
  pwd: 'webserver',
  roles: [{ role: 'readWrite', db: 'carrental' }]
});
db.createUser({
  user: "root",
  pwd: "example",
  roles: [{ role: "root", db: "admin" }]
});
```

### Sammlungen erstellen

Das Skript erstellt mehrere Sammlungen, die für die Verwaltung unserer Autovermietung erforderlich sind:

```javascript
const collections = [
  'keydata', 
  'performance_report', 
  'central', 
  'employee', 
  'customer', 
  'rentalagreement', 
  'vehicle', 
  'vehicle_costs', 
  'vehicle_cost_types', 
  'sys_admins'
];
collections.forEach(collection => {
  db.createCollection(collection, function(err, res) {
    if (err) throw err;
    console.log(\`Collection '\${collection}' created!\`);
  });
});
```

### Daten einfügen

Das Skript fügt initiale Datensätze in die verschiedenen Sammlungen ein. Hier sind einige Beispiele:

**Mitarbeiter hinzufügen**:

```javascript
const employees = [
  { _id: ObjectId(), lastname: 'Müller', firstname: 'Hans', job: 'Vertrieb', streetname: 'Herberstraße 20', region: 'Hamburg', zipcode: '20359', monthly_wage: 1500.00 },
  { _id: ObjectId(), lastname: 'Schmidt', firstname: 'Peter', job: 'HR', streetname: 'Bahnhofstraße 1', region: 'Berlin', zipcode: '10115', monthly_wage: 2000.00 },
  { _id: ObjectId(), lastname: 'Fischer', firstname: 'Robert', job: 'Kundenservice', streetname: 'Ettore-Bugatti-Straße 1', region: 'Köln', zipcode: '51149', monthly_wage: 1700.00 },
  { _id: ObjectId(), lastname: 'Schulz', firstname: 'Markus', job: 'Zentralleiter', streetname: 'Marienplatz 8', region: 'München', zipcode: '80331', monthly_wage: 5000.00 },
  { _id: ObjectId(), lastname: 'Peters', firstname: 'Robert', job: 'Fahrzeugwartung', streetname: 'Ettore-Bugatti-Straße 1', region: 'Köln', zipcode: '51149', monthly_wage: 2800.00 },
  { _id: ObjectId(), lastname: 'Berger', firstname: 'Andreas', job: 'Gutachter', streetname: 'Am Burghof 55', region: 'Frankfurt', zipcode: '60437', monthly_wage: 2900.00 },
  { _id: ObjectId(), lastname: 'Schneider', firstname: 'Johannes', job: 'Vertrieb', streetname: 'Alexanderplatz 1', region: 'Berlin', zipcode: '10178', monthly_wage: 1500.00 },
  { _id: ObjectId(), lastname: 'Fischer', firstname: 'Robert', job: 'HR', streetname: 'Unter den Linden 77', region: 'Berlin', zipcode: '10117', monthly_wage: 2000.00 },
  { _id: ObjectId(), lastname: 'Weber', firstname: 'Michael', job: 'Kundenservice', streetname: 'Friedrichstraße 43', region: 'Berlin', zipcode: '10969', monthly_wage: 1700.00 },
  { _id: ObjectId(), lastname: 'Meyer', firstname: 'Stefan', job: 'Zentralleiter', streetname: 'Potsdamer Platz 1', region: 'Berlin', zipcode: '10785', monthly_wage: 5000.00 },
  { _id: ObjectId(), lastname: 'Wagner', firstname: 'Andreas', job: 'Fahrzeugwartung', streetname: 'Kurfürstendamm 237', region: 'Berlin', zipcode: '10719', monthly_wage: 2800.00 },
  { _id: ObjectId(), lastname: 'Becker', firstname: 'Martin', job: 'Gutachter', streetname: 'Tauentzienstraße 9', region: 'Berlin', zipcode: '10789', monthly_wage: 2900.00 },
  { _id: ObjectId(), lastname: 'Bauer', firstname: 'Daniel', job: 'Vertrieb', streetname: 'Marienplatz 8', region: 'München', zipcode: '80331', monthly_wage: 1500.00 },
  { _id: ObjectId(), lastname: 'König', firstname: 'Robert', job: 'HR', streetname: 'Marienplatz 8', region: 'München', zipcode: '80331', monthly_wage: 2000.00 },
{ _id: ObjectId(), lastname: 'Lehmann', firstname: 'Martin', job: 'Gutachter', streetname: 'Ettore-Bugatti-Straße 1', region: 'Köln', zipcode: '51149', monthly_wage: 2900.00 },
  { _id: ObjectId(), lastname: 'Köhler', firstname: 'Daniel', job: 'Vertrieb', streetname: 'Am Burghof 55', region: 'Frankfurt', zipcode: '60437', monthly_wage: 1500.00 },
  { _id: ObjectId(), lastname: 'Herrmann', firstname: 'Robert', job: 'HR', streetname: 'Am Burghof 55', region: 'Frankfurt', zipcode: '60437', monthly_wage: 2000.00 },
  { _id: ObjectId(), lastname: 'Kaiser', firstname: 'Michael', job: 'Kundenservice', streetname: 'Am Burghof 55', region: 'Frankfurt', zipcode: '60437', monthly_wage: 1700.00 },
  { _id: ObjectId(), lastname: 'Möller', firstname: 'Stefan', job: 'Zentralleiter', streetname: 'Am Burghof 55', region: 'Frankfurt', zipcode: '60437', monthly_wage: 5000.00 },
  { _id: ObjectId(), lastname: 'Weiss', firstname: 'Andreas', job: 'Fahrzeugwartung', streetname: 'Am Burghof 55', region: 'Frankfurt', zipcode: '60437', monthly_wage: 2800.00 },
  { _id: ObjectId(), lastname: 'Hahn', firstname: 'Martin', job: 'Gutachter', streetname: 'Am Burghof 55', region: 'Frankfurt', zipcode: '60437', monthly_wage: 2900.00 },
  { _id: ObjectId(), lastname: 'Baumann', firstname: 'Daniel', job: 'Vertrieb', streetname: 'Unterländer Straße 66-68', region: 'Stuttgart', zipcode: '70435', monthly_wage: 1500.00 },
  { _id: ObjectId(), lastname: 'Schumacher', firstname: 'Robert', job: 'HR', streetname: 'Unterländer Straße 66-68', region: 'Stuttgart', zipcode: '70435', monthly_wage: 2000.00 },
  { _id: ObjectId(), lastname: 'Blum', firstname: 'Michael', job: 'Kundenservice', streetname: 'Unterländer Straße 66-68', region: 'Stuttgart', zipcode: '70435', monthly_wage: 1700.00 },
  { _id: ObjectId(), lastname: 'Winkler', firstname: 'Stefan', job: 'Zentralleiter', streetname: 'Unterländer Straße 66-68', region: 'Stuttgart', zipcode: '70435', monthly_wage: 5000.00 },
  { _id: ObjectId(), lastname: 'Beck', firstname: 'Andreas', job: 'Fahrzeugwartung', streetname: 'Unterländer Straße 66-68', region: 'Stuttgart', zipcode: '70435', monthly_wage: 2800.00 },
  { _id: ObjectId(), lastname: 'Roth', firstname: 'Martin', job: 'Gutachter', streetname: 'Unterländer Straße 66-68', region: 'Stuttgart', zipcode: '70435', monthly_wage: 2900.00 },
  { _id: ObjectId(), lastname: 'Arnold', firstname: 'Martin', job: 'Vertrieb', streetname: 'Flughafenstraße 120', region: 'Düsseldorf', zipcode: '40474', monthly_wage: 1500.00 },
  { _id: ObjectId(), lastname: 'Becker', firstname: 'Christian', job: 'HR', streetname: 'Flughafenstraße 120', region: 'Düsseldorf', zipcode: '40474', monthly_wage: 2000.00 },
  { _id: ObjectId(), lastname: 'Kuhn', firstname: 'Daniel', job: 'Kundenservice', streetname: 'Flughafenstraße 120', region: 'Düsseldorf', zipcode: '40474', monthly_wage: 1700.00 },
  { _id: ObjectId(), lastname: 'Keller', firstname: 'Johannes', job: 'Zentralleiter', streetname: 'Flughafenstraße 120', region: 'Düsseldorf', zipcode: '40474', monthly_wage: 5000.00 },
  { _id: ObjectId(), lastname: 'Günther', firstname: 'Markus', job: 'Fahrzeugwartung', streetname: 'Flughafenstraße 120', region: 'Düsseldorf', zipcode: '40474', monthly_wage: 2800.00 },
  { _id: ObjectId(), lastname: 'Schuster', firstname: 'Michael', job: 'Gutachter', streetname: 'Flughafenstraße 120', region: 'Düsseldorf', zipcode: '40474', monthly_wage: 2900.00 }
];
db.employee.insertMany(employees);
```

**Fahrzeuge hinzufügen**:

```javascript
const vehicles = [
  { _id: ObjectId(), numberplate: 'U-BC-123', fueltype: 'Benzin', vehicletype: 'PKW', dailyrate: 60, brand: 'BMW', model: '3er', ensurance: 120.00, original_price: 40000.00, milage: 20000, date_of_purchase: "15-06-2020", state: "frei" },
  { _id: ObjectId(), numberplate: 'U-CD-456', fueltype: 'Diesel', vehicletype: 'Transporter', dailyrate: 80, brand: 'Mercedes', model: 'Sprinter', ensurance: 150.00, original_price: 50000.00, milage: 30000, date_of_purchase: "20-07-2019", state: "frei" },
  { _id: ObjectId(), numberplate: 'U-EF-789', fueltype: 'Elektro', vehicletype: 'PKW', dailyrate: 70, brand: 'Tesla', model: 'Model 3', ensurance: 130.00, original_price: 60000.00, milage: 10000, date_of_purchase: "10-08-2021", state: "frei" },
  { _id: ObjectId(), numberplate: 'U-GH-012', fueltype: 'Hybrid', vehicletype: 'PKW', dailyrate: 65, brand: 'Toyota', model: 'Prius', ensurance: 110.00, original_price: 30000.00, milage: 25000, date_of_purchase: "05-09-2018", state: "frei" },
  { _id: ObjectId(), numberplate: 'U-IJ-345', fueltype: 'Benzin', vehicletype: 'LKW', dailyrate: 100, brand: 'MAN', model: 'TGX', ensurance: 200.00, original_price: 80000.00, milage: 50000, date_of_purchase: "15-10-2017", state: "frei" }
];
db.vehicle.insertMany(vehicles);
```

**Zentralen hinzufügen**:

```javascript
const centrals = [
  { _id: ObjectId(), name: 'Zentrale Hamburg', location: 'Flughafen', streetname: 'Herberstraße 20', region: 'Hamburg', zipcode: '20359', rent: 1000.00, employees: [employees[0]._id, employees[1]._id, employees[2]._id, employees[3]._id, employees[4]._id, employees[5]._id], vehicles: [vehicles[0]._id, vehicles[1]._id, vehicles[2]._id, vehicles[3]._id, vehicles[4]._id] },
  { _id: ObjectId(), name: 'Zentrale Berlin', location: 'Bahnhof', streetname: 'Bahnhofstraße 1', region: 'Berlin', zipcode: '10115', rent: 1200.00, employees: [employees[6]._id, employees[7]._id, employees[8]._id, employees[9]._id, employees[10]._id, employees[11]._id], vehicles: [vehicles[0]._id, vehicles[1]._id, vehicles[2]._id] },
  { _id: ObjectId(), name: 'Zentrale München', location: 'Stadtzentrum', streetname: 'Marienplatz 8', region: 'München', zipcode: '80331', rent: 1500.00, employees: [employees[12]._id, employees[13]._id, employees[14]._id, employees[15]._id, employees[16]._id, employees[17]._id], vehicles: [vehicles[1]._id, vehicles[2]._id, vehicles[3]._id] },
  { _id: ObjectId(), name: 'Zentrale Köln', location: 'Innenstadt', streetname: 'Ettore-Bugatti-Straße 1', region: 'Köln', zipcode: '51149', rent: 900.00, employees: [employees[18]._id, employees[19]._id, employees[20]._id, employees[21]._id, employees[22]._id, employees[23]._id], vehicles: [vehicles[2]._id, vehicles[3]._id, vehicles[4]._id] },
  { _id: ObjectId(), name: 'Zentrale Frankfurt', location: 'Innenstadt', streetname: 'Am Burghof 55', region: 'Frankfurt', zipcode: '60437', rent: 1300.00, employees: [employees[24]._id, employees[25]._id, employees[26]._id, employees[27]._id, employees[28]._id, employees[29]._id], vehicles: [vehicles[0]._id, vehicles[4]._id] }
];
db.central.insertMany(centrals);
```

**Kunden hinzufügen**:

```javascript
const customers = [
  { _id: ObjectId(), lastname: 'Hansen', firstname: 'Claus', phonenumber: '0123456789', email: 'claus.hansen@example.com', address: 'Musterstraße 1', driving_license: 'A12345678' },
  { _id: ObjectId(), lastname: 'Meier', firstname: 'Anna', phonenumber: '0987654321', email: 'anna.meier@example.com', address: 'Beispielweg 2', driving_license: 'B87654321' },
  { _id: ObjectId(), lastname: 'Schneider', firstname: 'Julia', phonenumber: '0123987654', email: 'julia.schneider@example.com', address: 'Testallee 3', driving_license: 'C12398765' },
  { _id: ObjectId(), lastname: 'Fischer', firstname: 'Peter', phonenumber: '0987123456', email: 'peter.fischer@example.com', address: 'Demoweg 4', driving_license: 'D09871234' },
  { _id: ObjectId(), lastname: 'Weber', firstname: 'Maria', phonenumber: '0123678901', email: 'maria.weber@example.com', address: 'Prüfstraße 5', driving_license: 'E01236789' }
];
db.customer.insertMany(customers);
```

**Mietverträge hinzufügen**:

```javascript
const rentalagreements = [
  { _id: 1, recieves: "20-06-2020", returned: "30-06-2020", discount: 10, vehicles: [vehicles[1]._id], centrals: [centrals[1]._id], customers: [customers[1]._id] },
  { _id: 2, recieves: "15-07-2020", returned: "25-07-2020", discount: 5, vehicles: [vehicles[2]._id], centrals: [centrals[2]._id], customers: [customers[2]._id] },
  { _id: 3, recieves: "01-08-2020", returned: "10-08-2020", discount: 15, vehicles: [vehicles[3]._id], centrals: [centrals[3]._id], customers: [customers[3]._id] },
  { _id: 4, recieves: "05-09-2020", returned: "15-09-2020", discount: 20, vehicles: [vehicles[4]._id], centrals: [centrals[4]._id], customers: [customers[4]._id] },
  { _id: 5, recieves: "10-10-2020", returned: "20-10-2020", discount: 10, vehicles: [vehicles[0]._id], centrals: [centrals[0]._id], customers: [customers[0]._id] }
];
db.rentalagreement.insertMany(rentalagreements);
```

**Fahrzeugkosten hinzufügen**:

```javascript
const vehicle_costs = [
  { _id: ObjectId(), vehicle_id: vehicles[0]._id, cost_type: 'Wartung', amount: 300.00, date: "01-05-2020" },
  { _id: ObjectId(), vehicle_id: vehicles[1]._id, cost_type: 'Versicherung', amount: 120.00, date: "15-06-2020" },
  { _id: ObjectId(), vehicle_id: vehicles[2]._id, cost_type: 'Reparatur', amount: 500.00, date: "20-07-2020" },
  { _id: ObjectId(), vehicle_id: vehicles[3]._id, cost_type: 'Kraftstoff', amount: 60.00, date: "10-08-2020" },
  { _id: ObjectId(), vehicle_id: vehicles[4]._id, cost_type: 'Steuern', amount: 100.00, date: "05-09-2020" }
];
db.vehicle_costs.insertMany(vehicle_costs);
```

**Systemadministratoren hinzufügen**:

```javascript
const sys_admins = [
  { _id: 1, username: 'admin', email: 'admin@admin.de', password: 'hashed_password' },
  { _id: 2, username: 'test', email: 'test@test.de', password: 'hashed_password' }
];
db.sys_admins.insertMany(sys_admins);
```

## Berechnungen und Zusatzinformationen

Das Skript enthält auch Funktionen zur Berechnung von Werten und zur Bereitstellung zusätzlicher Informationen:

**Berechnung der täglichen Kosten basierend auf dem Fahrzeugtyp**:

```javascript
function calculateCostPerDay(vehicleType) {
  switch (vehicleType) {
    case 'PKW':
      return Math.floor(Math.random() * (150 - 50 + 1)) + 50; // Zufällig zwischen 50-150
    case 'LKW':
      return Math.floor(Math.random() * (600 - 250 + 1)) + 250; // Zufällig zwischen 250-600
    case 'Transporter':
      return Math.floor(Math.random() * (180 - 20 + 1)) + 20; // Zufällig zwischen 20-180
    default:
      return 0;
  }
}
vehicles.forEach(vehicle => {
  vehicle.costPerDay = calculateCostPerDay(vehicle.vehicletype);
});
```

**Initialisierung des Zufallsgenerators für Fahrzeugkosten**:

```javascript
vehicle_costs.forEach(cost => {
  cost.amount = Math.floor(Math.random() * (500 - 50 + 1)) + 50; // Zufällig zwischen 50-500
});
```

## Autor
Nico Dahlhaus [KnusperKing](https://github.com/MultiKnacker)