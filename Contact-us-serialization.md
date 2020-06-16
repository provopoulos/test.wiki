### Intro
Σκοπός του ζητήματος αυτού αποτέλεσε η μετατροπή της στατικής εμφάνισης των δεδομένων στην ενότητα ['Επικοινωνία'](https://epic-hamilton-da9ac8.netlify.app/contact/) της ιστοσελίδας σε δομή δεδομένων, για λόγους ευέλικτης διαχείρισής τους και διατήρησης της συνοχής μεταξύ αποθετηρίου θέματος – δεδομένων.
* Η δομή αναπαράστασης και ανάλυσης των δεδομένων βρίσκεται στο αποθετήριο του θέματος @ `ioniodi/minimal-ionio/_includes/communication-info.html`
* Η δομή δεδομένων (με τα πραγματικά δεδομένα) βρίσκεται στο αποθετήριο των δεδομένων @ `ioniodi/sitegr/_data/contact.yml`

### Developer's Corner
#### Data Serialization:
Με την χρήση της YAML δημιουργήθηκε η δομή δεδομένων των στοιχείων επικοινωνίας. Αξιοποιήθηκε η λειτουργικότητα του κλειδιού – τιμής (key–value pairs) και της λίστας για την ταξινόμηση των επιμέρους δεδομένων.
```YAML
address: # Collection of KEY–VALUE PAIRS
  building: "Κτήριο Γραμματειών (Κτήριο 3)"
  street: "Πλατεία Τσιριγώτη 7 (πρώην Πλατεία Ψυχιατρείου)"
  zip: "Κέρκυρα, 49100"

contact_info: # Collection of lists
  email:
    - "cs@ionio.gr" # Multiple lines
    -
  tel: [2661087760, 2661087761, 2661087763, 2661087766] # Single line
```
#### Theme Integration:
Η άντληση των παραπάνω δεδομένων (με την συγκεκριμένη ταξινόμηση) προς εμφάνιση από το θέμα πραγματοποιείται με πολλαπλές δομές επανάληψης (όπου είναι απαραίτητο) για την επιστροφή της εκάστοτε πληροφορίας.
```html
{% assign addr = site.data.contact["address"] %} <!-- Simplifies path -->
<h5>{{addr.building}}<br>{{addr.street}}<br>{{addr.zip}}</h5> <!-- Returns values of B, S & Z keys -->

{% assign cnt_info = site.data.contact["contact_info"] %} <!-- Simplifies path -->
{%- for num in cnt_info.tel -%}
	<h5><a href="tel:+30{{num}}">{{num}}</a></h5> <!-- Returns every element stored in 'tel' list. -->
{%- endfor -%}
```
Οντότητες όπως τα τηλέφωνα επικοινωνίας μεταξύ άλλων συμπεριλαμβάνουν τα κατάλληλα [Uniform Resource Identifiers (URIs)](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier) προθέματα ώστε να παρέχουν την αντίστοιχη λειτουργικότητα.

#### Map Coordinates + GMaps:
Η υλοποίηση του χάρτη βασίζεται στο [jekyll-leaflet](https://davidjvitale.com/tech/jekyll-leaflet/) πρόσθετο (plug-in). Αξιοποιείται η λειτουργία των δεικτών για τον προσδιορισμό των συντεταγμένων των κτηρίων του Πανεπιστημίου. Ενδεικτικά παραδείγματα χρήσης του εν λόγω πρόσθετου είναι καταγεγραμμένα στην [επίσημη τεκμηρίωση](https://davidjvitale.com/tech/jekyll-leaflet/getting-started/).<br>
Σύμφωνα με τα παραδείγματα αυτά, η δομή δεδομένων στη συγκεκριμένη περίπτωση, διαμορφώθηκε ως εξής:
```YAML