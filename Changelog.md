## Additions

Registration of classes that have been added.

|Package|Changes|
|---|---|
|aslib.document|- DigitsExtractor<br>- DigitsJoiner|
|aslib.document.br|- CNPJUtils<br>- CPFUtils<br>- PISUtils<br>- RGUtils<br>- VoterTitleUtils|
|aslib.fx.dialog|- MessageDialogBuilder<br>- StackTraceDialogBuilder|
|aslib.net|- ConnectionChecker|
|aslib.os|- OperatingSystemDetector|
|aslib.parse|- BytesToStringParser<br>- MorserParser<br>- PrimitiveWrapperArrayParser<br>- StringLocalDateParser|
|aslib.time|- DateTimeFormatterLocale|
|aslib.util|- BiParsable<br>- Formattable<br>- Generable<br>- Parsable<br>- Validatable|

---

## Changes

Registration of changes that do not affect backwards compatibility.

|Package|Classes|Changes|
|---|---|---|
|aslib.cli|ClearScreen|Updated to use new OSDetector class.|
|aslib.filemanager|FileExtension|Fixed an issue with the extension of a HASH-type file.|
|aslib.security|HashCalculator|Updated to use the new BytesToStringParser class.|

---

## Incompatibility

Registration of changes that break backwards compatibility.

|Package|Changes|
|---|---|
|aslib.ia|- The GenderDetector class now implements the Parsable interface. What changes the name of the method used to parse the name.|
|aslib.exceptions|- The InvalidDateException class has been removed due to redundancy as the IllegalArgumentException class already exists.|
|aslib.fx.util|- The MessageDialog class has been replaced by the MessageDialogBuilder class from the 'aslib.fx.dialog' package.<br>- The StackTraceDialog class has been replaced by the StackTraceDialogBuilder class from the 'aslib.fx.dialog' package.|
|aslib.net|- The connection checking method of the ConnectionStatus class has been moved to the dedicated ConnectionChecker class from the same package.|
|aslib.os|- The operating system detect method of the OSType class has been moved to the dedicated OperatingSystemDetector class of the same package.<br>- The OSType class has been renamed to OperatingSystem.|
|aslib.time|- The DateParser class has been replaced by the StringLocalDateParser class from the 'aslib.parse' package.<br>- The DateFormatterLanguage classe has been replaced by the DateTimeFormatterLocale classe of the same package.|
|aslib.util|- The DocumentUtils class has been replaced by the respective class in the 'aslib.document' package.<br>- The classes CNPJUtils, CPFUtils, PISUtils, RGUtils were replaced by the respective classes from the 'aslib.document.br' package.<br>- The VoterRegistrationUtils class was replaced by the VoterTitle class from the 'aslib.document.br' package.<br>- The GenderType class has been renamed to Gender.<br>- The MorseCodifier class has been replaced by the MorserParser class from the 'aslib.parse' package.|
