# 📝 Bookmarklet Memo (v1.0)

A sleek, lightweight bookmarklet for quick note-taking without leaving your current webpage. All your notes are saved securely in your browser's local storage.

## ✨ Features

- **🚀 Floating Interface**: A modern, dark-themed overlay that appears on top of any website.
- **💾 Local Persistence**: Automatically saves your notes to `localStorage`. Your data stays in your browser.
- **📄 Export to Text**: Save your notes as a `.txt` file with a single click.
- **📋 Clipboard Integration**: Easily copy your entire memo to the clipboard.
- **⌨️ Keyboard Shortcuts**: Press `ESC` to quickly close the memo.
- **🎨 Premium UI**: Beautiful dark mode design with responsive layout and smooth shadows.

## 🛠️ How to Use

### 1. Installation
To use this bookmarklet, create a new bookmark in your browser and paste the following code into the **URL** field:

```javascript
javascript:(()=>{const ID="bookmark-memo-host";const KEY="bookmark_memo_note_v1";const DEFAULT_FILE_NAME="memo.txt";const existing=document.getElementById(ID);if(existing){const frame=existing.querySelector("iframe");const txt=frame&&frame.contentDocument&&frame.contentDocument.getElementById("txt");if(txt){txt.focus();txt.setSelectionRange(txt.value.length,txt.value.length);}return;}let note="";try{note=localStorage.getItem(KEY)||"";}catch(e){}const host=document.createElement("div");host.id=ID;host.style.position="fixed";host.style.top="16px";host.style.right="16px";host.style.width="min(420px,calc(100vw - 32px))";host.style.height="min(70vh,700px)";host.style.zIndex="2147483647";host.style.borderRadius="14px";host.style.overflow="hidden";host.style.boxShadow="0 18px 48px rgba(0,0,0,.35)";host.style.border="1px solid rgba(255,255,255,.12)";host.style.background="#111";const mount=document.body||document.documentElement;if(!mount){alert("This page is not ready yet.");return;}const frame=document.createElement("iframe");frame.setAttribute("title","Quick Memo");frame.style.width="100%";frame.style.height="100%";frame.style.border="0";frame.style.display="block";host.appendChild(frame);mount.appendChild(host);const doc=frame.contentWindow.document;doc.open();doc.write('<!doctype html><html><head><meta charset="utf-8"><title>Quick Memo</title><style>html,body{margin:0;height:100%;background:#111;color:#e6e6e6;font:14px/1.5 Consolas,Monaco,monospace}body{display:flex;flex-direction:column}.bar{display:flex;gap:8px;align-items:center;padding:12px;border-bottom:1px solid #2b2b2b;background:#1a1a1a}.title{flex:1;font-weight:700;color:#8ec5ff}button{border:0;border-radius:8px;padding:9px 12px;font:inherit;color:#fff;cursor:pointer}#copy{background:#1565c0}#save{background:#2e7d32}#clear{background:#b23b3b}#close{background:#4a4a4a}textarea{flex:1;width:100%;box-sizing:border-box;border:0;outline:none;resize:none;padding:16px;background:#111;color:#e6e6e6;font:14px/1.5 Consolas,Monaco,monospace}</style></head><body><div class="bar"><div class="title">Quick Memo</div><button id="copy" type="button">Copy</button><button id="save" type="button">Save</button><button id="clear" type="button">Clear</button><button id="close" type="button">Close</button></div><textarea id="txt" spellcheck="false" placeholder="Write here..."></textarea></body></html>');doc.close();const txt=doc.getElementById("txt");txt.value=note;txt.focus();txt.setSelectionRange(txt.value.length,txt.value.length);const persist=()=>{try{localStorage.setItem(KEY,txt.value);}catch(e){}};txt.addEventListener("input",persist);doc.getElementById("save").addEventListener("click",()=>{const requestName=frame.contentWindow.prompt("Save memo as",DEFAULT_FILE_NAME);if(requestName===null)return;const trimmedName=requestName.trim()||DEFAULT_FILE_NAME;const fileName=/\.[^./\\]+$/.test(trimmedName)?trimmedName:trimmedName+".txt";const blob=new Blob([txt.value],{type:"text/plain;charset=utf-8"});const a=doc.createElement("a");a.href=URL.createObjectURL(blob);a.download=fileName;a.click();setTimeout(()=>URL.revokeObjectURL(a.href),1000);});doc.getElementById("copy").addEventListener("click",async()=>{try{await navigator.clipboard.writeText(txt.value);}catch(e){txt.select();doc.execCommand("copy");txt.setSelectionRange(txt.value.length,txt.value.length);}});doc.getElementById("clear").addEventListener("click",()=>{if(!frame.contentWindow.confirm("Clear the memo?"))return;txt.value="";persist();txt.focus();});doc.getElementById("close").addEventListener("click",()=>host.remove());doc.addEventListener("keydown",e=>{if(e.key==="Escape")host.remove();});})();
```

### 2. Take Notes
Click your newly created bookmark on any webpage to open the memo pad. Type away, and your changes will be saved instantly.

## 📄 License
MIT License
