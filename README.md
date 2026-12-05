# ByteTwin

Compare two local files byte for byte. ByteTwin locates the first differing byte and checks whether removing a UTF-8 BOM, converting CRLF to LF, or replacing nonbreaking spaces with ordinary spaces would make the files exactly equal.

## Try it

Open `index.html` in a browser. Choose your two files together, or put one in each slot. The built-in demo uses invented text. It needs no installation, account, or network. Files are read locally, and ByteTwin does not write changes back to them.

The limit is 8 MiB per file. ByteTwin can locate byte differences in binary files; format explanations are for UTF-8 text. It does not infer how other applications will behave and is not a line-by-line diff tool.
