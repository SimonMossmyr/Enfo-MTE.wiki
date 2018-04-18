# How to open in World Editor
The `.w3x` under the [Releases](https://github.com/SimonMossmyr/Enfo-MTE/releases) tab is optimized and put under protection, so you can't open it in World Editor. To do this you require at least WarCraft III 1.29 and some third party software:

- [SharpCraft WEX Bundle v0.1.3.0](https://www.hiveworkshop.com/threads/sharpcraft-world-editor-extended-bundle.292127/),
- [MPQMaster v1.2.0](https://www.hiveworkshop.com/threads/mpq-master-v1-2-0.62935/).

Install said software and then proceed with these steps:

1. Clone this repo anywhere,
2. Make a copy of any `.w3x` map and place it anywhere. Some can be found in `X:\...\WarCraft III\Maps\FrozenThrone`,
3. Make a copy of `X:\...\Enfo-MTE-repository\mpq-listfile.txt` and place it in MPQMaster's listfile directory `X:\...\MPQ master v1.2.0\mpqmaster\Listfiles\`,
4. Open up said map in MPQMaster with the listfile and delete _all_ files in it,
5. Import all files and directories found in `X:\...\Enfo-MTE-repository\w3x-mpq-raw\` into the map,
6. Open the map using SharpCraft WEX.

Done. Make sure the map compiles and is playable using the Test Map button.