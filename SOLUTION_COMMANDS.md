# Umbra CS301L exam solution - run commands

## Local setup (Node 22.12+ or Node 24)
```bash
cd Umbra
npm ci
npm run build
npm test
npm start
```
Open http://127.0.0.1:3000/

Local role passwords:
- director / director-local
- observer / observer-local
- analyst / analyst-local

## Local verification (while server is running; second terminal)
```bash
npm run smoke
npm run field
npm run load
```
For field rehearsal, copy the campaign id printed by `npm run field` and use it in the browser. Replay an exported campaign:
```bash
node scripts/replay.cjs exports/NAME.json 4
```

## Docker network profile
```bash
node scripts/setup.cjs
docker compose config --quiet
docker compose up -d --build --wait
docker compose ps
```
Open http://127.0.0.1:8080/ and use the role passwords generated in `.env`.
Grafana: http://127.0.0.1:3100/ (admin + GRAFANA_PASSWORD from .env)
Prometheus: http://127.0.0.1:9090/

In another PowerShell terminal:
```powershell
$env:BASE_URL="http://127.0.0.1:8080"
node --env-file=.env scripts/rehearsal.cjs
node --env-file=.env scripts/field.cjs
node --env-file=.env scripts/load.cjs
```
In bash:
```bash
export BASE_URL=http://127.0.0.1:8080
node --env-file=.env scripts/rehearsal.cjs
node --env-file=.env scripts/field.cjs
node --env-file=.env scripts/load.cjs
```

## Train and evaluate forecast model
```bash
npm run train
npm run evaluate
```
The generation command recreates synthetic nights/model data, so make a backup first:
```bash
cp data/nights.json data/nights.backup.json
cp data/model.json data/model.backup.json
node scripts/generate.cjs
npm run train
npm run evaluate
```
Keep the trained `data/model.json` with your release. The scenario catalogue is `data/sky.json`.

## Change input and prove it
Edit `data/sky.json` before startup (e.g. change budget, station cost, or one candidate radius), then:
```bash
npm run build
npm test
npm start
```
Use a new campaign id after changing inputs. Include before/after score and optimizer output in the exam report.

## Stop Docker services
```bash
docker compose down
```
This retains the named database volume. To remove stored database data too:
```bash
docker compose down -v
```
