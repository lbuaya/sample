# Receipt Generator Template - Customization Guide

This is a customizable receipt generator template that you can adapt for your own business or organization. Follow the steps below to make it your own!

## 🚀 Quick Start

1. Open `Receipt_Generator_Template.html` in your browser
2. Start customizing the TODO sections (see below)
3. Replace placeholder images with your own
4. Test the functionality
5. Share or deploy!

## 📋 Customization Checklist

### Step 1: Update Brand Colors

Open the HTML file and find the CSS `:root` section (around line 14):

```css
:root {
  --brand: #334364;        /* Primary brand color */
  --muted: #6b7280;        /* Muted text color */
  --dark: #111827;         /* Dark text color */
}
```

**TODO:** Replace these hex color codes with your brand colors.

### Step 2: Update Company Information

Find the receipt header section (around line 612):

```html
<img class="seal" src="your_logo.png" alt="Company Logo" />
<div class="company">
  <h1>YOUR COMPANY NAME</h1>
  <p>Your Company Tagline</p>
</div>
```

**TODO:** 
- Replace `your_logo.png` with your actual logo file
- Update company name
- Update tagline/description

### Step 3: Update Authorized Signatories

Find the validation section (around line 664):

```html
<div class="validated">
  <div><strong>Validated By:</strong></div>
  <div style="margin-top:6px; position:relative; top:-25px;">
    <img id="sig-brent" src="sig_jugueta.png" style="height:50px; margin-bottom:-10px; position:relative; top:10px;" alt="sig_jugueta"><br>
    <span id="name-brent" style="position:relative; top:0px;">Rylle Meekho Jugueta</span><br>
    <span id="role-brent">Finance Officer</span>
  </div>
  ...
</div>
```

**TODO:**
- Replace `sig_jugueta.png` and `sig_buaya.png` with your signature image files
- Update officer names (example template names: Rylle Meekho Jugueta, Lead Gabrielle Buaya)
- Update position titles

### Step 4: Update Verification Text

Find the barcode note (around line 627):

```html
<div class="barcode-note">Verified by Finance Officers</div>
```

**TODO:** Update with your verification text

### Step 5: Update Application Prefix

In the JavaScript section (around line 684), find:

```javascript
const APP_PREFIX = 'receipt_app'; // Change this to your app name
```

**TODO:** Change `receipt_app` to a unique identifier for your application (e.g., `mystore` or `mybusiness`). This prevents localStorage conflicts with other applications.

### Step 6: Customize Payment Methods (Optional)

Find the payment type dropdown (around line 551):

```html
<select id="input-payment">
  <option>Cash</option>
  <option>GCash</option>
  <option>Bank Transfer</option>
  <!-- TODO: Add more payment methods as needed -->
</select>
```

**TODO:** Add or remove payment methods as needed for your business.

### Step 7: Update Terms and Conditions (Optional)

Find the note section (around line 638):

```html
<div class="note">
  <small>Note: Once an invoice is created, the purchase is final and non-refundable. 
  Please review details before payment.</small>
</div>
```

**TODO:** Update with your own terms and conditions.

### Step 8: Update Customer Information Fields (Optional)

The template includes fields for:
- Name
- Grade and Section
- Email
- Payment Type

**TODO:** If you don't need "Grade and Section" (e.g., if you're not a school), you can:
1. Remove or rename the field in the UI section (around line 545)
2. Update the corresponding display section (around line 660)

## 🎨 Required Assets

You'll need to provide these image files in the same directory as the HTML file:

1. **Logo:** `your_logo.png` (100px width recommended)
2. **Signature 1:** `sig_jugueta.png` (transparent background recommended) - Template example for first signatory
3. **Signature 2:** `sig_buaya.png` (transparent background recommended) - Template example for second signatory

**Note:** The template uses example officer names (Rylle Meekho Jugueta, Lead Gabrielle Buaya) and their signature files. Replace these with your own authorized signatories.

### Creating Signature Images

1. Sign on white paper with a dark pen
2. Take a clear photo or scan
3. Use an online tool like [remove.bg](https://www.remove.bg/) to remove the background
4. Save as PNG with transparency

## ⚙️ Optional Features

### Google Sheets Integration

The template includes optional Google Sheets integration to automatically save receipt data.

**To enable:**

1. Create a Google Sheet
2. Go to **Extensions > Apps Script**
3. Create a script that accepts POST requests with receipt data
4. Deploy as a web app
5. Paste the deployment URL in the "Google Sheets Setup" section

**Example Apps Script:**

```javascript
function doPost(e) {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  const data = JSON.parse(e.postData.contents);
  
  sheet.appendRow([
    data.invoice,
    data.name,
    data.grade,
    data.email,
    data.payment,
    data.date,
    data.total
  ]);
  
  return ContentService.createTextOutput('Success');
}
```

**If you don't need Google Sheets integration:**
- Simply leave the URL field empty
- The app will work perfectly without it

### Encoder Screen Integration

The template includes commented-out code for a separate encoder screen (around line 687).

**To enable:**
1. Uncomment the encoder screen section in the HTML
2. Create a separate `Encoder_Screen.html` file
3. Implement the screen to send messages via `postMessage` API

**If you don't need this feature:**
- Leave it commented out or delete the commented section

### Preset Items

The preset items feature allows you to save frequently used items for quick selection.

**To use:**
1. Click "+ Add Preset Item"
2. Enter item name and price
3. Items will appear in dropdown when adding receipt items
4. Items are saved in browser localStorage

## 🖨️ Printing Configuration

The template is configured for A4 paper size with auto-print functionality.

**Features:**
- Auto-prints after clicking "Done"
- Filename is based on invoice number
- Optimized for A4 paper
- Removes UI elements when printing

## 📱 Mobile Responsive

The template includes mobile-responsive design:
- Stacked layout on small screens
- Toggle button to show/hide receipt preview
- Touch-friendly buttons

## 🔧 Browser Compatibility

Works best in modern browsers:
- ✅ Chrome/Edge (Recommended)
- ✅ Firefox
- ✅ Safari
- ⚠️ Internet Explorer (Not supported)

## 💾 Data Storage

The template uses browser localStorage to store:
- Invoice counter (auto-increments daily)
- Preset items
- Google Sheets URL (if configured)
- Recent customer data (for auto-fill)

**Note:** All data is stored locally in the browser. Clearing browser data will reset everything.

## 🐛 Troubleshooting

### Issue: Logo doesn't appear
**Solution:** Make sure the image file is in the same directory as the HTML file and the filename matches exactly (case-sensitive).

### Issue: Print doesn't work
**Solution:** Make sure popups are enabled for the page. Some browsers block the print dialog.

### Issue: Barcode doesn't generate
**Solution:** Make sure the JsBarcode library is loading. Check your internet connection or download the library locally.

### Issue: Invoice numbers restart
**Solution:** This is normal. The counter resets daily and uses YYYYMMDD format in the invoice number.

## 📄 License

This template is provided as-is for you to customize and use. Feel free to modify it for your needs!

## 🤝 Contributing

If you make improvements to this template:
1. Document your changes
2. Share with others
3. Consider creating a pull request if this is on GitHub

## 📞 Support

For questions or issues:
1. Check the TODO comments in the code
2. Review this README thoroughly
3. Test in different browsers
4. Check browser console for errors (F12)

---

**Happy Customizing! 🎉**

Remember: All customization points are marked with `TODO:` comments in the code. Use your text editor's search function to find them all!
