This page gives solutions to some frequently asked questions, and common problems:

#### When I try to make a PDF, Wrap gives an error/a warning: `no Courier Prime installed`

For the best results Wrap uses Courier Prime by Alan Dague-Greene, which you can download for free from the [Quote-Unquote Apps's website](https://quoteunquoteapps.com/courierprime/).

On Windows and macOS we try to fallback on Courier New, Linux doesn't have a generally available monospace font thus Courier Prime is required there.

#### I want to write in a non-Latin language, is this possible with Wrap?
We use Unicode throughout the program so Fountain/Wrap files with non ASCII characters will be processed fine, however when exporting to PDF, Wrap uses Courier Prime by default which does not support non-Latin alphabets. Luckily there are solutions for most left to right languages:

If you use the Cyrillic alphabet you can use the adapted Courier Prime by Dmitry Novikov <http://dimkanovikov.pro/courierprime/>.

When the language you speak uses the Greek alphabet and you use Windows or macOS, remove Courier Prime. Wrap will fallback on Courier New which does support the Greek alphabet.

> **Note about future v0.2.0**  
> The next version includes font selection and FreeMono, the latter supports most languages and is available on
> all target platforms.