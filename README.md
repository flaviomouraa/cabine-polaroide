# Cabine Polaroide

App que tira fotos estilo polaroide (5,5 × 8,5 cm) organizadas por turma. A tela inicial mostra só as turmas; dentro da turma, quem tira a foto vê apenas o nome e a câmera. Ver as fotos, baixar o PDF, mudar as configurações e sair da turma pedem a senha da turma. Cada turma vira um PDF com folhas A4: 11 por folha (6 em pé + 5 deitadas) ou 9 por folha (todas em pé), em 300 dpi.

- `index.html`: o app (fonte).
- `tools/build_pwa.py`: gera `docs/` (site instalável, publicado pelo GitHub Pages). Rode depois de mudar `index.html`.
- `android/`: APK Android (WebView com câmera ao vivo). Compilado pelo GitHub Actions (`.github/workflows/apk.yml`) e publicado em Releases.

Imprima sempre em **tamanho real / 100%**.
