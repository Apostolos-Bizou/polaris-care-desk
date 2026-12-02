# Polaris Care Desk · Handoff v1.0 · 03/12/2026

Πηγή: η σελίδα Notion «Polaris Care Desk · Interim Manual Ops» (τελευταία ενημέρωση 21/11/2026).
Link: https://app.notion.com/p/37b0cef97043811eb966c8205c3bc2af

## 1. Τι είναι

Κονσόλα για τη χειροκίνητη διαχείριση των περιστατικών από τους direct providers της Polaris.
Δουλεύει μέχρι να έρθει το Next2Care. Είναι το blueprint του Next2Care.

- Κατάσταση: Mockup live (Φάση 1). Μόνο ψεύτικα στοιχεία. Καμία πραγματική πληροφορία μελών.
- Live: https://apostolos-bizou.github.io/polaris-care-desk/
- Repo: https://github.com/Apostolos-Bizou/polaris-care-desk (δημόσιο)
- Τελευταίο commit στο main: fbba905 (21/11/2026)
- Τοπικός φάκελος: C:\Users\akage\Documents\Projects\POLARIS\polaris-care-desk
- Αντίγραφο του spec: C:\Users\akage\Documents\Projects\Next2MCL\Product-Specs
- Stack: ένα αρχείο HTML, vanilla JS, SheetJS, GitHub Pages.

## 2. Αρχεία του repo

- index.html: η έκδοση με την εξαγωγή CBMS (αυτή είναι το demo).
- index-basic.html: η παλιά απλή έκδοση.
- helpline.js και helpline.css: η ενότητα Helpline.
- Polaris-Care-Desk_MCL-Portability.docx: το spec για τη μεταφορά στο Next2Care.
- docs/Polaris_Care_Desk_Operator_Guide.docx: οδηγός χειριστή.
- README.md.
- Η έκδοση για πραγματικά στοιχεία (polaris-care-desk-local.html) μένει μόνο τοπικά.

## 3. Τι κάνει

- Case Board και φόρμα νέου αιτήματος.
- Ροή 8 βημάτων: Request, Membership, Availment, Preliminary LOA, Discharge docs, Final LOA, Payment, Ledger update. Στην οθόνη φαίνονται 5 φάσεις.
- Τα επείγοντα (ER 1.1 και 1.2) δεν περνούν από Preliminary LOA.
- Έλεγχος πριν από κάθε LOA: ενημερωμένο ledger και καμία εκκρεμής αξίωση.
- Αυτόματη έγκριση εξωτερικών έως Php 5.000.
- Case ID: PC-YYMM-NNN-XX, όπου XX = EI, EO, NI, NO.
- Αλλαγή κατηγορίας μέσα στη ροή, με καταγραφή.
- Case Tracking και αναζήτηση σε όλα τα πεδία.
- Κάρτες παρόχων και γιατρών, φόρμα νέου παρόχου, πίνακας χρεώσεων νοσοκομείου.
- Payment Run ανά περιστατικό: πληρωμή 5 εργάσιμες μετά το Final LOA.
- Invoice nominal και payable. Μερική εξόφληση όταν το payable είναι μικρότερο.
- Αυτόματος μοναδικός αριθμός μέλους.
- Εξαγωγή CBMS: PAID CLAIMS (24 στήλες) και FUNDED LOA (17 στήλες), συμφωνία με την τράπεζα.
- Helpline: inbox όλων των καναλιών, board, καρτέλα αιτήματος, wallboard, KPIs, ρόλοι, ημερολόγιο ενεργειών.
- Φίλτρα και ταξινόμηση σε κάθε πίνακα.
- UI στα αγγλικά. Ο οδηγός είναι δίγλωσσος (11 ενότητες).

## 4. Κανόνες

- Mockup δεν σημαίνει προϊόν. Καμία πραγματική πληροφορία στο δημόσιο repo ή στο GitHub Pages.
- Πραγματικά στοιχεία μόνο τοπικά, στον υπολογιστή.
- Οι κωδικοί demo της Helpline μένουν στο Keeper. Ποτέ σε αρχεία.
- Οι πραγματικές καταχωρίσεις Helpline μένουν στο Polaris Helpline Hub.
- Πάροχοι στο Next2-360. Έγγραφα στο Next2DMS. Μέλη και αξιώσεις μεταβατικά από το Polaris 1 (απόφαση 128).
- Επικοινωνία με τα άλλα projects μέσα από το Κέντρο συντονισμού:
  https://app.notion.com/p/42a0cef97043812a8b4dd3e4df784fc3

## 5. Επόμενα βήματα

1. Έλεγχος του Helpline από την ομάδα Polaris.
2. Validation με την ομάδα Polaris Admin.
3. Κοινοί ορισμοί δεδομένων για το Next2Care (ανοιχτό αίτημα στο Κέντρο συντονισμού).
4. Μεταφορά της λογικής (8 βήματα, κανόνες, Case ID, κατηγορίες) στο Next2Care ως lib/lifecycle.ts.
5. Το Quick Reference σε .docx (υπάρχει ως σελίδα Notion).
