# PUML 서버를 사용해 PUML 렌더링하는 방법

### SVG
```powershell
Invoke-WebRequest -Uri https://www.plantuml.com/plantuml/svg -Method Post -ContentType 'text/plain' -InFile '<puml file path>' -OutFile '<output.svg>'
```
```sh
curl -s -X POST -H "Content-Type: text/plain" \
  --data-binary @'<puml file path>' \
  https://www.plantuml.com/plantuml/svg \
  -o '<output.svg>'
```

### PNG
```powershell
Invoke-WebRequest -Uri https://www.plantuml.com/plantuml/png -Method Post -ContentType 'text/plain' -InFile '<puml file path>' -OutFile '<output.png>'
```
```sh
curl -s -X POST -H "Content-Type: text/plain" \
  --data-binary @'<puml file path>' \
  https://www.plantuml.com/plantuml/png \
  -o '<output.png>'
```

### ASCII (txt)
```powershell
Invoke-WebRequest -Uri https://www.plantuml.com/plantuml/txt -Method Post -ContentType 'text/plain' -InFile '<puml file path>' -OutFile '<output.txt>'
```
```sh
curl -s -X POST -H "Content-Type: text/plain" \
  --data-binary @'<puml file path>' \
  https://www.plantuml.com/plantuml/txt \
  -o '<output.txt>'
```

### URL-encoded string (base64 변형)
```powershell
$response = Invoke-WebRequest -Uri https://www.plantuml.com/plantuml/uml -Method Post -ContentType 'text/plain' -InFile '<puml file path>'
$encoded = $response.Content
Write-Host "https://www.plantuml.com/plantuml/svg/$encoded"
```
```sh
encoded=$(curl -s -X POST -H "Content-Type: text/plain" \
  --data-binary @'<puml file path>' \
  https://www.plantuml.com/plantuml/uml)
echo "https://www.plantuml.com/plantuml/svg/$encoded"
```