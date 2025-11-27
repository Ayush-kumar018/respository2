# respository2
<!doctype html>
<html>
<head>
<meta charset="utf-8"/><title>Notes — Markdown Preview</title>
<style>
  body{font-family:Arial;margin:0;display:flex;height:100vh}
  textarea{width:50%;padding:12px;border-right:1px solid #ddd;resize:none;border:0;font-size:14px}
  iframe{width:50%;border:0}
  header{padding:8px;background:#111;color:#fff}
</style>
</head>
<body>
  <div style="flex:1;display:flex;flex-direction:column">
    <header>Markdown Editor</header>
    <textarea id="md" placeholder="# Write markdown..."></textarea>
  </div>
  <iframe id="preview"></iframe>

<script>
  const mdEl = document.getElementById('md');
  const preview = document.getElementById('preview');

  function render(){
    const md = mdEl.value || '# Hello';
    // tiny markdown -> html (very small subset)
    const html = md
      .replace(/^### (.*$)/gim, '<h3>$1</h3>')
      .replace(/^## (.*$)/gim, '<h2>$1</h2>')
      .replace(/^# (.*$)/gim, '<h1>$1</h1>')
      .replace(/\*\*(.*?)\*\*/gim, '<strong>$1</strong>')
      .replace(/\*(.*?)\*/gim, '<em>$1</em>')
      .replace(/\n/g, '<br/>');
    preview.srcdoc = `<html><body style="font-family:Arial;padding:12px">${html}</body></html>`;
  }

  mdEl.addEventListener('input', render);
  mdEl.value = '# My Notes\n\nStart typing...';
  render();
</script>
</body>
</html>
