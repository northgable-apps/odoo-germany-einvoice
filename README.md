# Odoo and German e-invoices: what the error messages mean and what to change

Odoo 17, 18, 19 and 20 write XRechnung and ZUGFeRD files for Germany. With some quite ordinary invoices the official validator (by KoSIT) rejects the file. With others the file passes, and something in it is wrong all the same.

This page lists the messages, what is behind each of them, and what to change in Odoo. None of it needs an add-on. We wrote the invoices ourselves in December 2026, in all four versions (Community, chart of accounts SKR03), and put the XRechnung files through the validator.

**Look for your message:** press Ctrl+F and type the code, or a few words of the text.

- [The validator names a rule](#the-validator-names-a-rule): BR-DE-8, BR-CO-26, UBL-SR-53, PEPPOL-EN16931-R010 and others
- [Odoo stops with "Errors occurred while creating the EDI document"](#odoo-stops-with-errors-occurred-while-creating-the-edi-document)
- [No message, and still wrong](#no-message-and-still-wrong): only a PDF arrives, old files go out again, reverse charge, delivery date, Skonto
- [Check a file yourself](#check-a-file-yourself)
- [Your message isn't here?](#your-message-isnt-here)

## The validator names a rule

Your customer, a public authority's portal or the KoSIT validator sends back a code. Most of the texts are in German.

| Rule | Its text | What is behind it in Odoo | Odoo |
|---|---|---|---|
| [UBL-SR-53](#ubl-sr-53-the-customer-has-no-vat-number) | CompanyID (VAT Identifier) must be stated when providing the PartyTaxScheme/TaxScheme/ID. | The customer has no VAT number | 18, 19, older 17 |
| [PEPPOL-EN16931-R010](#peppol-en16931-r010-ibr-080-ibr-063-the-customer-has-no-electronic-address) | Buyer electronic address MUST be provided | The customer has neither a VAT number nor an e-mail address | 17 |
| [BR-DE-8, BR-DE-9](#br-de-8-br-de-9-br-de-10-br-de-11-city-or-zip-code-is-missing) | Das Element "Buyer city" (BT-52) / "Buyer post code" (BT-53) muss übermittelt werden. | City or ZIP code is missing in the customer's address | 17 to 20 |
| [BR-DE-10, BR-DE-11](#br-de-8-br-de-9-br-de-10-br-de-11-city-or-zip-code-is-missing) | Das Element "Deliver to city" (BT-77) / "Deliver to post code" (BT-78) muss übermittelt werden, wenn die Gruppe "DELIVER TO ADDRESS" (BG-15) übermittelt wird. | The same in the delivery address | 17 to 20 |
| [BR-CO-26](#br-co-26-br-de-16-br-s-02-your-company-only-has-a-tax-number) | In order for the buyer to automatically identify a supplier, the Seller identifier (BT-29), the Seller legal registration identifier (BT-30) and/or the Seller VAT identifier (BT-31) shall be present. | Your own company has no VAT ID | 17 to 20 |
| [BR-DE-16](#br-co-26-br-de-16-br-s-02-your-company-only-has-a-tax-number) | Wenn in einer Rechnung die Steuercodes S, Z, E, AE, K, G, L oder M verwendet werden, muss mindestens eines der Elemente "Seller VAT identifier" (BT-31), "Seller tax registration identifier" (BT-32) oder "SELLER TAX REPRESENTATIVE PARTY" (BG-11) übermittelt werden. | The same | 17 to 20 |
| [BR-S-02](#br-co-26-br-de-16-br-s-02-your-company-only-has-a-tax-number) | An Invoice that contains an Invoice line (BG-25) where the Invoiced item VAT category code (BT-151) is "Standard rated" shall contain the Seller VAT Identifier (BT-31), the Seller tax registration identifier (BT-32) and/or the Seller tax representative VAT identifier (BT-63). | The same | 17 to 20 |
| [BR-CO-09](#br-co-09-a-tax-number-in-the-field-for-the-vat-id) | The Seller VAT identifier (BT-31), the Seller tax representative VAT identifier (BT-63) and the Buyer VAT identifier (BT-48) shall have a prefix in accordance with ISO code ISO 3166-1 alpha-2 | A German tax number stands in the field for the VAT ID | 17 to 20 |
| [BR-AE-02](#reverse-charge--13b-ustg-goes-out-as-exempt-from-tax) | An Invoice that contains an Invoice line (BG-25) where the Invoiced item VAT category code (BT-151) is "Reverse charge" shall contain the Seller VAT Identifier (BT-31) [...] and the Buyer VAT identifier (BT-48) and/or the Buyer legal registration identifier (BT-47). | Reverse charge with the right code, but the customer's VAT number is missing | 17 to 20 |
| [BR-IC-02](#a-delivery-to-another-eu-country-without-the-customers-vat-number) | [...] "Intra-community supply" shall contain the Seller VAT Identifier (BT-31) or the Seller tax representative VAT identifier (BT-63) and the Buyer VAT identifier (BT-48). | A tax-free EU delivery, and the customer's VAT number is missing | 17 to 20 |
| [BR-DE-18](#cash-discount-skonto-is-missing-in-the-xrechnung) | Skonto Zeilen in [...] müssen diesem regulärem Ausdruck entsprechen: [...] Die Informationen zur Gewährung von Skonto müssen wie folgt im Element "Payment terms" (BT-20) übermittelt werden: [...] | The line with the cash discount is not written the way the rule wants it | 17 to 20 |
| [BR-29](#odoo-17-a-wrong-billing-period-in-every-zugferd-file) | If both Invoicing period start date (BT-73) and Invoicing period end date (BT-74) are given then the Invoicing period end date (BT-74) shall be later or equal to the Invoicing period start date (BT-73). | Odoo 17 writes your payment terms as a billing period | 17 |
| [BR-FXEXT-CO-32](#zugferd-unit-prices-with-more-than-two-decimals) (a warning of ZUGFeRD 2.6, which applies from 4 January 2027; not of the KoSIT validator) | For each invoice line (BG-25) [...] the absolute value of (Invoice line net amount (BT-131) - (Item net price (BT-146 [...] | ZUGFeRD: the unit price is rounded to two decimals, after a discount for example | 17 to 20 |

### UBL-SR-53: the customer has no VAT number

Clubs and doctors, for example. Odoo 18 and 19 write a tax block without a number into the XRechnung. Odoo 20 doesn't.

Odoo 17 did it, too, until Odoo repaired it on 16 December 2026 ([odoo#307643](https://github.com/odoo/odoo/pull/307643), for 17 only). An older copy still does it, the official Docker image included: `odoo:17.0` is from 8 September 2026 (looked at on 2 January 2027). `odoo --version` shows the date of yours.

1. If the customer does have a VAT number, type it into the contact. Done.
2. If not, open the tab "Invoicing" in the contact. The electronic address stands under "Customer Invoices". Odoo has chosen "Germany VAT" there, and the number next to it is missing.
3. Change it to "Electronic mail" and type the customer's e-mail address next to it. For a public authority choose "Germany Leitweg-ID" and type its Leitweg-ID.

In Odoo 17 the group is called "Electronic Invoicing", and choosing "Electronic mail" sets the field "Format" above it back to "Factur-X (CII)", which is ZUGFeRD. Choose "XRechnung CIUS" there again if your customer needs an XRechnung.

If you change the country or the VAT number of the contact later, look once more: Odoo fills this field again.

### PEPPOL-EN16931-R010, IBR-080, IBR-063: the customer has no electronic address

The contact has neither a VAT number nor an e-mail address. Odoo 18, 19 and 20 say so themselves: "Buyer Electronic Address / Endpoint ID is missing [IBR-080]." and "Buyer Electronic Address Scheme Identifier is missing [IBR-063]." Odoo 17 says nothing, only the validator notices.

Type the e-mail address into the contact. In Odoo 20 that is enough, and in Odoo 17 if your copy is from 16 December 2026 or later. In Odoo 18 and 19, and in an older Odoo 17, the next message is UBL-SR-53, so do steps 2 and 3 above as well.

### BR-DE-8, BR-DE-9, BR-DE-10, BR-DE-11: city or ZIP code is missing

Odoo writes the XRechnung even if the contact has no city or no ZIP code, and says nothing about it. Complete the address in the contact and, if there is one, in the delivery address.

### BR-CO-26, BR-DE-16, BR-S-02: your company only has a tax number

Within Germany a tax number (Steuernummer) is enough on an invoice (§ 14 (4) UStG). But Odoo can't cope with it alone: in the XRechnung it is missing, even if it stands in the field "St.-Nr." of your company, and a ZUGFeRD file isn't written at all ("The field 'Tax ID' is required on ...").

Type in your VAT ID (USt-IdNr.) under "Settings", "Companies". If you have none, you can apply for one at the Bundeszentralamt für Steuern. Every business gets one on request (§ 27a UStG).

Don't count on the validator here: if your company has an e-mail address as its electronic address, it accepts the XRechnung of Odoo 17, 18 and 19, although your e-mail address stands where the tax number should be.

### BR-CO-09: a tax number in the field for the VAT ID

Typing the tax number into the field for the VAT ID doesn't help, neither for your company nor for the customer. If your customer has no VAT ID, leave the field empty.

## Odoo stops with "Errors occurred while creating the EDI document"

"EDI document" means the e-invoice. Something is missing, so Odoo hasn't written it and hasn't sent the invoice. In German the message is "Bei der Erstellung des EDI-Dokuments sind Fehler aufgetreten".

| Odoo says | What helps |
|---|---|
| The field 'Phone' is required on [your company].<br>Odoo 17 and 18: At least one of the following fields 'Phone', 'Mobile' is required on [your company]. | Settings, Companies, Update Info: type in a phone number |
| The field 'Email' is required on [your company]. | The same place: an e-mail address |
| The field 'Tax ID' is required on [your company]. | The same place: your VAT ID. [You only have a tax number?](#br-co-26-br-de-16-br-s-02-your-company-only-has-a-tax-number) |
| Your company's SteuerNummer is not compatible with your state | Choose the federal state first, then type in the tax number. The message also comes when no state is chosen yet |
| Your company's SteuerNummer is not valid | Mostly a digit is missing. Take the number from your tax assessment, with the slashes |
| The field 'Country' is required on [customer].<br>The country is required for the customer.<br>Buyer Country Code is missing [IBR-011]. | The country in the customer's contact, for customers in Germany, too. All three mean the same |
| The field 'Tax ID' is required on [customer]. | The customer's VAT number is missing. Odoo 17 asks for it with tax-free deliveries to other EU countries |
| The field 'Sanitized Account Number' is required on the Recipient Bank.<br>The field 'Recipient Bank' is required on [invoice]. | No field has that name. Your bank account is missing on the invoice: tab "Other Info", field "Recipient Bank". With an XRechnung Odoo says nothing when it is missing |
| Each invoice line should have at least one tax. | A line has no tax. For 0 %, too, Odoo has a tax of its own, for example for § 13b |
| Each invoice line shall have one and only one tax. | A line has two taxes. Remove one, or make two lines of it |
| Each invoice line should have a product or a label.<br>Line 1: Item name is missing [IBR-025]. | The text of a line is empty. Set the invoice to draft and type it in |
| You cannot remove parts of the audit trail. | [Odoo 17, see below](#odoo-17-you-cannot-remove-parts-of-the-audit-trail) |

## No message, and still wrong

### The customer only gets a PDF

Odoo 18, 19 and 20 create every new contact without an e-invoice format. Odoo 19 and 20 also show the field in developer mode only.

1. Odoo 19 and 20: switch on the developer mode ("Settings", at the very bottom).
2. Open the contact, tab "Invoicing". If the field is still missing, open the contact a second time.
3. Under "eInvoice format" choose "Germany (ZUGFeRD)" for companies, "Germany (XRechnung)" for public authorities and whoever asks for it. The contact needs a country, too: without one, Odoo writes no valid e-invoice and doesn't say so.

In Odoo 17 the contact gets its format by itself, but the e-invoice is only right when the box with the name of the format is ticked in the window "Send & Print", and after the installation it is empty. Then Odoo checks nothing, and your customer gets a PDF that is no valid ZUGFeRD invoice. To have it ticked every time: "Configuration", "Settings" in the "Invoicing" app, "Default Sending Options", "Peppol format".

Send, don't print: a PDF made with "Print" holds no valid e-invoice.

### You corrected the invoice, and the old files go out again

Odoo writes the PDF and the e-invoice when you send an invoice for the first time, and keeps both. Send it again, and the same files go out, even if you have corrected the contact, the tax or the format in the meantime.

If your customer refused the invoice:

1. "Reset to Draft".
2. Odoo 17 only: open the attachments with the paper clip. Save the old PDF and the old XML file in another place, because in Germany you have to keep for eight years what has gone out (§ 14b (1) UStG). Then click the bin on each of the two once. Odoo 18, 19 and 20 put them aside by themselves.
3. Correct what is wrong. Type into the terms and conditions below the lines, with your own number and date: "Diese E-Rechnung berichtigt und ersetzt unsere Rechnung Nr. INV/2027/00012 vom 12.01.2027." Without it, the tax office can ask for the VAT a second time (UStAE 14c.1 (4)).
4. Confirm and send.

If your customer has already booked it, leave it as it is and ask your tax adviser how to correct it.

### Odoo 17: "You cannot remove parts of the audit trail"

Only a PDF went out the first time, without the e-invoice, and now Odoo wants to write the e-invoice into that PDF. A reset to draft doesn't help. Click the paper clip below the invoice, then the bin on the PDF, and confirm. Odoo keeps the PDF under a new name. Type into the terms and conditions, with your own number and date: "Diese E-Rechnung berichtigt und ersetzt unsere Rechnung Nr. INV/2027/00012, die wir am 12.01.2027 als PDF gesendet haben." Then "Send & Print" once more, this time with the box for the format ticked.

### Reverse charge (§ 13b UStG) goes out as "exempt from tax"

The tax "0% C" of the German chart of accounts becomes the code E, "Exempt from tax". The right code is AE.

1. "Configuration", "Taxes", the tax "0% C", tab "Advanced Options".
2. Tax Category Code: "AE - Vat Reverse Charge". Tax Exemption Reason Code: "VATEX-EU-AE - Reverse charge".
3. The same for "0% MOB" if you sell mobile phones and similar goods under § 13b.

In Odoo 17 and 18 the two fields only show up after you install the module `account_edi_ubl_cii_tax_extension`. It comes with Odoo.

BR-AE-02: with the code AE the rules demand the customer's VAT number, so ask your customer for it.

### Services for companies in other EU countries go out as goods

The tax "0% EU" becomes the code K, "Intra-Community supply", which means goods. If your customer owes the tax for a service, the code has to be AE: change the tax "0% EU" as above. For goods Odoo has a tax of its own, "0% EU D". Leave that one alone.

### A delivery to another EU country without the customer's VAT number

Odoo 18, 19 and 20 say nothing and send a tax-free invoice without the number. Odoo 17 does the same with an XRechnung. The number belongs on the invoice (§ 14a (3) UStG), and without a valid number of the customer the delivery isn't tax-free (§ 6a UStG): you owe the VAT. The validator finds it as BR-IC-02.

### The Leitweg-ID is missing

German authorities need their Leitweg-ID in the buyer reference (BT-10). If there is none, Odoo writes "N/A". The validator is happy with that, the authority can't assign the invoice. Type the Leitweg-ID into the contact: as the electronic address, or in the tab "Sales & Purchase" in the field "Reference". The field "Customer Reference" on the invoice is something else: it goes into the file as the order number.

### The invoice date stands in the file as the delivery date

If the field "Delivery Date" is empty, Odoo puts the invoice date there when you confirm. If you bill in January for work done in December, that is wrong: type it in while the invoice is still a draft. Odoo 19 and 20 also have a "Taxable Supply Date" above it. It doesn't get into the XRechnung. Type your date into both.

### Cash discount (Skonto) is missing in the XRechnung

Odoo keeps the discount in the payment term and writes nothing about it into the XRechnung. Type two lines into the text of the payment term, with Shift+Enter between them:

```
#SKONTO#TAGE=14#PROZENT=2.00#
Zahlbar in 30 Tagen, bei Zahlung in 14 Tagen 2 % Skonto
```

BR-DE-18 comes when the sentence stands in the same line as the # signs, or when that line is the last one, has a comma instead of the point, or only one decimal behind it.

### ZUGFeRD: unit prices with more than two decimals

1,000 screws at 0.0045 euros make 4.50 euros. The ZUGFeRD file of Odoo 18, 19 and 20 then has a unit price of 0.00. Discounts are hit, too, in all four versions: 19.99 euros less 3 % is 19.3903 euros, and the file says 19.39. Times 100 pieces, that no longer gives the line total. ZUGFeRD 2.6 applies from 4 January 2027 and has a new warning for it (rule BR-FXEXT-CO-32). It is a warning, not an error: the line total, the VAT and the amount to pay are right.

Odoo 18, 19 and 20: send an XRechnung, it has the exact price, or sell per 100 or 1,000 pieces. Odoo 17: set the decimal accuracy "Product Price" to four or more digits (developer mode, Settings, Technical).

### Odoo 17: a wrong billing period in every ZUGFeRD file

Odoo 17 writes a billing period from the invoice date to the due date into every ZUGFeRD file. Those are your payment terms, not the time of the service. No setting switches it off. The XRechnung of Odoo 17 has no such period.

### ZUGFeRD 2.6 applies from 4 January 2027: what changes for Odoo?

Nothing to install and no setting to change. The publishers call the new version "[fully backward compatible](https://www.ferd-net.de/en/downloads/publications/details/zugferd-26-english)", and the file doesn't say which version it was written for: it only names its profile, and the name of the profile that Odoo uses (EXTENDED) has stayed the same. One new rule can bring a warning at your customer's end: BR-FXEXT-CO-32, see [unit prices](#zugferd-unit-prices-with-more-than-two-decimals).

## Check a file yourself

- The KoSIT validator is free and runs on your own computer. It needs Java and works on the command line: [validator](https://github.com/itplr-kosit/validator), [rules for XRechnung](https://github.com/itplr-kosit/validator-configuration-xrechnung).
- Or drop the file on [our free check for invoices from Odoo](https://northgable.app/odoo-e-invoice-check). It names the mistake and the field in Odoo to change. The invoice stays on your computer.

More detail on every point, with pictures: [in English](https://northgable.app/odoo-xrechnung-errors), [auf Deutsch](https://northgable.app/odoo-xrechnung-fehler).

## Your message isn't here?

[Open an issue](../../issues/new) with the text of the message and your version of Odoo, in English or German. Please leave out real names, numbers and invoices: everything here is public. For anything you don't want to show, write to hello@northgable.app. We answer.

## Who writes this

Northgable, a brand of Viitatec Oy, Finland. We also make an add-on that checks every e-invoice in Odoo before it goes out and corrects most of what stands above: [E-Invoice Check Germany](https://apps.odoo.com/apps/modules/19.0/einvoice_check_germany), and [a free version](https://apps.odoo.com/apps/modules/19.0/einvoice_check_free) that checks one invoice at the press of a button. Both are in Odoo's own store, for Odoo 17 to 20. Nothing on this page needs either of them.

Northgable is independent: Odoo, KoSIT and FeRD have nothing to do with this page. It is not tax advice.
