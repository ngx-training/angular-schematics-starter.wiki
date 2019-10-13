## Execute schematic

Open an additional terminal session and execute the following commands.

```bash
npm run build
cd dist/

schematics .:<schematic-name>

# use --dry-run false to create files
schematics .:<schematic-name> --dry-run false
```