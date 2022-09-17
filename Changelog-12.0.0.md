## Overview

From this version, the library is updated to use the Java language level 11 and its modular design. This version is not compatible with previous releases because there is a big change in the packages structure and in the classes. Furthermore, several packages and classes were added and removed.

Each API has been moved to a dedicated package, each one stores all the classes necessary for its functioning.

---

## Library Map

The table below shows all the packages and all the classes within each package, along with a brief description.

<table>

<th>Package</th>
<th>Purpose</th>
<th>Classes</th>
<th>Description</th>

<tr>
<td rowspan="2">aslib.ai.genderdetector</td>
<td rowspan="2">Detect the gender of a person analysing its name.</td>
<td>Detector</td>
<td>Interface that defines the structure of the gender detector classes.</td>
</tr>

<tr>
<td>Gender</td>
<td>Enum that holds the gender information.</td>
</tr>

<tr>
<td>aslib.ai.genderdetector.bra</td>
<td>Brazilian implementation of the API.</td>
<td>BrazilianDetector</td>
<td>Responsible for the name analysis.</td>
</tr>

<tr>
<td>aslib.convert.array</td>
<td>Perform conversions with arrays.</td>
<td>PrimitiveWrapperArrayConverter</td>
<td>Converts primitive arrays in wrapper arrays and vice-versa.</td>
</tr>

<tr>
<td rowspan="5">aslib.convert.morsecodifier</td>
<td rowspan="5">Perform conversions between morse code and text.</td>
<td>Converter</td>
<td>Interface that defines the structure of the converter classes.</td>
</tr>

<tr>
<td>Dictionary</td>
<td>Stores the dictionary and methods to translate the characters.</td>
</tr>

<tr>
<td>MorseCodifier</td>
<td>Entry point of the API.</td>
</tr>

<tr>
<td>MorseToTextConverter</td>
<td>Responsible to convert morse code to text.</td>
</tr>

<tr>
<td>TextToMorseConverter</td>
<td>Responsible to convert text to morse code.</td>
</tr>

<tr>
<td rowspan="6">aslib.convert.numericbase</td>
<td rowspan="6">Perform numeric base conversions.</td>
<td>Base2Converter</td>
<td>Responsible to convert between base 10 and base 2.</td>
</tr>

<tr>
<td>Base8Converter</td>
<td>Responsible to convert between base 10 and base 8.</td>
</tr>

<tr>
<td>Base16Converter</td>
<td>Responsible to convert between base 10 and base 16.</td>
</tr>

<tr>
<td>Base36Converter</td>
<td>Responsible to convert between base 10 and base 36.</td>
</tr>

<tr>
<td>BaseConverter</td>
<td>Interface that defines the structure of the converter classes.</td>
</tr>

<tr>
<td>NumericBaseConverter</td>
<td>Entry point of the API.</td>
</tr>

<tr>
<td rowspan="4">aslib.document</td>
<td rowspan="4">Perform some operations with documents, like generation, formatting and validation.</td>
<td>Document</td>
<td>Base interface of the API, defines the methods to be used publicly.</td>
</tr>

<tr>
<td>DocumentInternal</td>
<td>Interface with methods intended to be used internally in the API.</td>
</tr>

<tr>
<td>DocumentUtils</td>
<td>Utility class used internally in the API.</td>
</tr>

<tr>
<td>NullDocumentException</td>
<td>Exception thrown when a provided document is null.</td>
</tr>

<tr>
<td rowspan="6">aslib.document.bra</td>
<td rowspan="6">Brazilian implementation of the API.</td>
<td>BrazilianDocument</td>
<td>Entry point of the API implementation.</td>
</tr>

<tr>
<td>CNPJ</td>
<td>Responsible for operations with CNPJ.</td>
</tr>

<tr>
<td>CPF</td>
<td>Responsible for operations with CPF.</td>
</tr>

<tr>
<td>PIS</td>
<td>Responsible for operations with PIS.</td>
</tr>

<tr>
<td>RG</td>
<td>Responsible for operations with RG.</td>
</tr>

<tr>
<td>VoterTitle</td>
<td>Responsible for operations with VoterTitle.</td>
</tr>

<tr>
<td>aslib.javafx.dialog</td>
<td>Provide classes to construct dialog boxes.</td>
<td>MessageDialog</td>
<td>Constructs message dialogs and stack trace dialogs.</td>
</tr>

<tr>
<td rowspan="2">aslib.javafx.filemanager</td>
<td rowspan="2">Provide classes to select files easily.</td>
<td>FileOpener</td>
<td>Creates graphical windows to select files and folders.</td>
</tr>

<tr>
<td>FileType</td>
<td>Enum that holds a set of file types and its extensions.</td>
</tr>

<tr>
<td rowspan="2">aslib.network</td>
<td rowspan="2">Contains classes to perform network operations.</td>
<td>NetworkStatus</td>
<td>Enum that defines the status of the network.</td>
</tr>

<tr>
<td>NetworkStatusChecker</td>
<td>Responsible to check the status of the network. It is accessible from the NetworkStatus enum.</td>
</tr>

<tr>
<td rowspan="2">aslib.operatingsystem</td>
<td rowspan="2">Contains classes to perform operating system operations.</td>
<td>OperatingSystem</td>
<td>Enum that defines the operating system.</td>
</tr>

<tr>
<td>OperatingSystemDetector</td>
<td>Responsible to detect the operating system where the app is running on. It is accessible from the OperatingSystem enum.</td>
</tr>

<tr>
<td rowspan="7">aslib.security.hash</td>
<td rowspan="7">Generate hash checksums.</td>
<td>AlgorithmNotFoundException</td>
<td>Exception thrown when the hash algorithm is not found.</td>
</tr>

<tr>
<td>BytesGenerator</td>
<td>Responsible for generate the hashes from a bytes array.</td>
</tr>

<tr>
<td>FileGenerator</td>
<td>Responsible for generate the hashes from a file.</td>
</tr>

<tr>
<td>Generator</td>
<td>Interface that defines the structure of the generator classes.</td>
</tr>

<tr>
<td>HashChecksumGenerator</td>
<td>Entry point of the API.</td>
</tr>

<tr>
<td>PathGenerator</td>
<td>Responsible for generate the hashes from a path.</td>
</tr>

<tr>
<td>StringGenerator</td>
<td>Responsible for generate the hashes from a string.</td>
</tr>
</table>
