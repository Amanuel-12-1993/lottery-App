# የዕጣ መግዣ ስርዓት (GitHub Pages + Supabase)

ይህ ፓኬጅ በGitHub Pages ላይ በቀጥታ ለመስቀል የተዘጋጀ ነው።

## ፋይሎች
- `index.html` — ከSupabase (`lottery_state`, `id = 'main'`) ጋር የተገናኘ ዋና ገጽ
- `manifest.json` — PWA መግለጫ
- `sw.js` — Service Worker

## የGitHub Pages አሰራር
1. በGitHub ላይ አዲስ **Public** repository ይፍጠሩ (ለምሳሌ `lottery-app`)።
2. የዚህን ZIP ፋይል ውስጥ ያሉትን 3 ፋይሎች (`index.html`, `manifest.json`, `sw.js`) ወደ repository-ው root ይስቀሉ።
3. **Settings → Pages → Branch: main / (root)** → **Save** ይጫኑ።
4. ሊንኩ ሲከፈት ከላይ **"ከSupabase ጋር ተገናኝቷል (Live)"** ማለቱን ያረጋግጡ።
