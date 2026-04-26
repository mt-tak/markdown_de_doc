# README


Markdown + draw.io + git + VS Codeでドキュメント作成が捗る！


![](block_diagram.drawio.svg)



``` wavedrom
{ "signal": [
  { "name": "CLK",  "wave": "P......." },
  { "name": "CS_N", "wave": "1.0....1" },
  { "name": "MOSI", "wave": "x.=.=.=.x", "data": ["CMD", "ADDR", "DATA"] },
  { "name": "MISO", "wave": "x......=x", "data": ["DATA"] }
]}
```