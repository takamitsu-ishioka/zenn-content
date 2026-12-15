# zenn-content

Zenn articles by Yamada Kisaburo (Ishioka Takamitsu): https://zenn.dev/kisaburo_y  

This repository is published through Zenn's GitHub integration. When you push to `main`, the changed `articles/<slug>.md` files are synced to Zenn.  
Articles with `published: false` are drafts.  

The source of truth for articles is `articles/<number>_<title>/article.md` in note-article-manager. The Zenn version (`article_zenn.md`) converted from it is copied here. When making edits, fix the source of truth and convert again.  

When deleting an article, delete it from the Zenn dashboard first, and then delete it from here as well (if it remains here, it will be restored on the next push).
