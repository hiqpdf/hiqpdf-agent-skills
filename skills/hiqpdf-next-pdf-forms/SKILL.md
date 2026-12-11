---
name: hiqpdf-next-pdf-forms
description: "Handle interactive PDF forms with HiQPdf Next: turn the controls of an HTML form into PDF fields through PdfFormOptions (naming of the fields, fonts, mapping of required and read-only, submit and reset actions, controls left out), build text, check box, radio button, combo box, list box and push button fields in code, and use PdfEditor.Form on existing PDFs to read, fill, import FDF or XFDF, export, flatten, rename and remove their fields."
---

# HiQPdf Next: HTML forms converted to PDF forms

To make HiQPdf HTML to PDF Converter turn HTML form controls into interactive PDF form fields automatically, set the `Document.GeneratePdfFormFields` property to true. The `HtmlToPdf.Document` property gives access to the object of type `Document`

All types are in the `HiQPdf.Next` namespace. The target platform decides which single NuGet package
to install: `HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` and `HiQPdf.Next.MacOS` are examples.

## Types this skill covers

- **`PdfFormOptions`**: The options that control how HTML form controls become interactive PDF form fields
- **`PdfFieldNamingMode`**: Chooses the way the names of the PDF fields are derived from the HTML form controls
- **`PdfSubmitBehavior`**: Chooses the way submit actions get generated for the PDF buttons
- **`PdfSubmitFormat`**: The format a PDF form uses at the moment it is submitted
- **`PdfValidationBehavior`**: Decides the mapping from the validation metadata of the HTML to the behavior of the PDF form
- **`PdfForm`**: A loaded document exposes its interactive form through this class. With it you read the document fields, give them values, change how they look, and flatten, remove or rename them. Saving the document writes the changes
- **`PdfFormField`**: Base class for every interactive form field that code can create: text fields, check boxes, radio button groups, combo boxes, list boxes and push buttons. No two fields of a document may share a name. To build a hierarchy, put a dot in the name, as in "address.city"
- **`PdfWidgetFormField`**: Base class for the form fields that occupy a single rectangle of a page. Positions are in points. In a document being created they are measured from the top left corner of the page content area, which lies inside the margins; in an edited document they are measured from the top left corner of the page
- **`PdfTextField`**: The interactive form field for text: the user enters one line of text or several lines in it
- **`PdfCheckBoxField`**: An interactive form field shown as a check box
- **`PdfCheckBoxStyle`**: Which symbol a check box or radio button shows when it is selected
- **`PdfRadioGroupField`**: An interactive form field made of several radio buttons, of which the user can select one. Call AddButton to add the buttons; different pages are allowed for them
- **`PdfRadioButton`**: One button inside a radio button group, shown in a single rectangle of a page. Its position is in points: measured from the top left corner of the page content area when the document is being created, and from the top left corner of the page when the document is edited
- **`PdfChoiceFormField`**: Base class for combo boxes and list boxes, the form fields in which the user picks from a list of options
- **`PdfComboBoxField`**: The combo box field of an interactive form: a list that drops down and lets the user select one option
- **`PdfListBoxField`**: The list box field of an interactive form: a list that scrolls and lets the user select one option or more
- **`PdfChoiceOption`**: A single option in a list box or a combo box
- **`PdfPushButtonField`**: The push button field of an interactive form; a click on it performs an action
- **`PdfPushButtonLayout`**: How a push button arranges its icon and its caption
- **`PdfFormFieldType`**: Tells what type a form field has
- **`PdfFormFieldBorderStyle`**: The style of the border around a form field
- **`PdfFormFieldVisibility`**: Whether a form field is visible on screen and in print
- **`PdfFormFieldInfo`**: Describes a form field that was read from an existing document: the type, the current value, the options and the placements in the pages
- **`PdfFormFieldWidgetInfo`**: Where a form field is placed in a page. Some fields have several placements; a radio button group, for instance, has one placement per button
- **`PdfFormFieldActions`**: What the PDF viewer does when the events of a form field occur. There is one property per event; it holds the action for that event, or null if no action is performed. Only JavaScript actions are accepted for the keystroke, format, validate and calculate events
- **`PdfFieldAction`**: An action that the PDF viewer carries out in response to a form field event, a click on a push button for example. Create the available actions with the static methods of this class. To chain several actions use PdfFieldAction.Next; the viewer then performs them one after the other
- **`PdfSubmitFormAction`**: A submit action: the values of the form fields are sent to a URL
- **`PdfResetFormAction`**: A reset action: the form fields go back to their default values
- **`PdfHideFieldsAction`**: The action for showing form fields or hiding them
- **`PdfImportDataAction`**: The action for importing the values of form fields out of a FDF file
- **`PdfOpenUrlAction`**: The action that makes the web browser open a URL
- **`PdfJavaScriptAction`**: The action for executing JavaScript code inside the PDF viewer
- **`PdfNamedAction`**: One of the actions the PDF viewer has predefined, for example a jump to the next page or the print dialog being opened
- **`PdfGoToPageAction`**: The action that brings a page of the document into view
- **`PdfGoToNamedDestinationAction`**: The action that brings a named destination of the document into view

In total: 35 types and 228 public members. Look up any member in `references/api.md`, which holds
the full list and the shipped summaries; a member name absent from it must not be guessed.

PDF forms can be handled in three ways:

| Goal | API to use |
|---|---|
| Get PDF fields out of the controls of an HTML form | `HtmlToPdf.Document.PdfFormOptions` (controls matched by `ExcludedFieldsSelector` stay static) |
| Add fields in code, to a new document or to an existing one | `PdfDocument.AddFormField`, `PdfEditor.AddFormField` together with `PdfTextField`, `PdfCheckBoxField`, `PdfRadioGroupField`, `PdfComboBoxField`, `PdfListBoxField`, `PdfPushButtonField` |
| Work on the fields of an existing document: read, fill, import, export, flatten, rename or remove | `PdfEditor.Form` (`PdfForm`) |

Inside one document every field name is unique. Push button actions and field events (`PdfFormFieldActions`) are built
from the `PdfFieldAction` types. These cover submit, reset, hiding fields, data import, opening a URL, going to a page or to
a named destination, JavaScript, and the named actions of the viewer. Document scripts are added with
`PdfDocument.AddJavaScript` and `PdfEditor.AddJavaScript`, and the actions can call the functions defined in them.
To turn the fields into static page content, set `PdfEditor.Flatten = true`.

## Forms converted from HTML

The 2 samples of this topic are in `references/examples.md`, in full.

The whole topic in the documentation: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/create-pdf-forms-from-html-forms.htm

- Documentation page about PDF forms created out of HTML forms: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/create-pdf-forms-from-html-forms.htm

## Forms built in code

Code can create the fields of an interactive PDF form in two places. In a document that `PdfDocument` is creating, call the `PdfDocument.AddFormField(PdfFormField)` method. In an existing document loaded in `PdfEditor`, call `PdfEditor.AddFormField(PdfFormField)`. Each field has a name, a position, a size and an appearance. A field may be marked required or read-only, and scripts and actions that the PDF viewer executes can be attached to it. This topic covers only the fields created from code; for the fields of a HTML form, the HTML to PDF converter does the conversion automatically, as described in the topic.

### Types of fields

```csharp
// A text field with a maximum length displayed in separate cells
PdfTextField accessCodeField = new PdfTextField("accessCode", 1, 130, 110, 120, 22)
{
    Font = fieldFont,
    BorderColor = PdfColor.Gray,
    MaxLength = 6,
    Comb = true,
    Description = "Six character access code"
};
pdfDocument.AddFormField(accessCodeField);

// A combo box with a selected option
PdfComboBoxField countryField = new PdfComboBoxField("country", 1, 130, 144, 180, 22) { Font = fieldFont };
countryField.AddOption("Austria", "AT");
countryField.AddOption("Romania", "RO");
countryField.SelectedValue = "RO";
pdfDocument.AddFormField(countryField);

// A group of radio buttons; each button is placed in a page
PdfRadioGroupField ticketField = new PdfRadioGroupField("ticketType") { SelectedValue = "standard" };
ticketField.AddButton("standard", 1, 130, 181, 14, 14);
ticketField.AddButton("premium", 1, 230, 181, 14, 14);
pdfDocument.AddFormField(ticketField);
```

### Actions and scripts

```csharp
// The total is computed by the viewer from the other fields
totalField.Actions.Calculate = new PdfJavaScriptAction(
    "var prices = { standard: 350, premium: 500, student: 120 };" +
    "event.value = prices[this.getField('ticketType').value] || 0;");

// The buttons submit the form as FDF, reset it and print the document
submitButton.Action = new PdfSubmitFormAction("https://www.example.com/register") { Format = PdfSubmitFormat.Fdf };
resetButton.Action = new PdfResetFormAction(null);
printButton.Action = new PdfNamedAction(PdfNamedActionType.Print);

// The document level script defines a function used by the validate script of the email field
pdfDocument.AddJavaScript("function isValidEmail(value) { return value.length == 0 || value.indexOf('@') > 0; }");
emailField.Actions.Validate = new PdfJavaScriptAction(
    "if (!isValidEmail(event.value)) { app.alert('The email address is not valid'); event.rc = false; }");
```

`references/examples.md` has the complete code of the 3 samples that belong to this topic.

Documentation page of this topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/create-pdf-forms-from-code.htm

## Filling, flattening, editing forms

After a document is loaded, `PdfEditor` returns its interactive form as a `PdfForm` object from the `PdfEditor.Form` property. Through this object you can read the document fields, set their values, import values from a FDF or XFDF file, change how the fields look, make fields read-only or hidden, rename them, remove them, and flatten them into static content. An export of the current values as FDF is possible too. Nothing is written until the document is saved with `PdfEditor.Save`. To find out whether the loaded document has a form at all, check `PdfEditor.ContainsForm`.

### Reading fields

```csharp
foreach (PdfFormFieldInfo field in pdfEditor.Form.Fields)
{
    string value = field.Type == PdfFormFieldType.ListBox && field.Values.Count > 0
        ? string.Join(", ", field.Values) : field.Value;
    Console.WriteLine("{0} ({1}): {2}", field.Name, field.Type, value);
}
```

### Filling fields

```csharp
PdfForm form = pdfEditor.Form;

form.SetValue("fullName", "John Smith");
form.SetValue("country", "DE");
form.SetValue("ticketType", "premium");
form.SetChecked("newsletter", true);
form.SetValues("sessions", new[] { "Keynote", "Panel discussion" });

// The values of a FDF file fill the fields with the same names
form.ImportData(fdfData);
```

### Flattening fields

```csharp
// Only the fields with a value become static content; the other fields stay editable
foreach (string fieldName in form.FieldNames)
{
    string value = form.GetValue(fieldName);
    if (!string.IsNullOrEmpty(value) && value != "Off")
        form.FlattenField(fieldName);
}
```

For the full code of the 4 samples of this topic, open `references/examples.md`.

Read the full topic here: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/fill-flatten-and-edit-pdf-forms.htm

## Rules for every sample

- A converter instance serves one conversion only. For each conversion make a new converter,
  because the same instance throws when it is called a second time.
- Assign the static field `Licensing.SerialNumber` one time in the process, and do it before any conversion runs.
- For each conversion method there is also an asynchronous form. Its name ends in `Async`, and it accepts a `CancellationToken`.

## Code you can run

The samples shown above are available in a form that compiles: https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
