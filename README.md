<div align="center">
  <h1>AWESOME ZOLA</h1>
  <p>A collection of awesome Zola resources</p>
</div>

<p align="center">
<a href="https://github.com/owasp-noir/noir/blob/main/CONTRIBUTING.md">
<img src="https://img.shields.io/badge/CONTRIBUTIONS-WELCOME-000000?style=for-the-badge&labelColor=black"></a>
<a href="https://www.getzola.org/">
<img src="https://img.shields.io/badge/Zola%20Documents-000000?style=for-the-badge&logo=&logoColor=white"></a>
<a href="https://github.com/getzola/zola">
<img src="https://img.shields.io/badge/Github-000000?style=for-the-badge&logo=github&logoColor=white"></a>
<a href="https://zola.discourse.group/">
<img src="https://img.shields.io/badge/Forum-000000?style=for-the-badge&logo=discourse&logoColor=white"></a>
</p>

The official Zola documentation is excellent, and most questions can be resolved by reading it carefully. However, this collection was created for my own reference to remember various pieces of information not found in the official guides.

## Zola

Zola is a fast and flexible static site generator written in Rust. It comes as a single executable with no dependencies, making it incredibly easy to install and use. It includes many built-in features out-of-the-box, such as Sass/SCSS compilation, syntax highlighting, table of contents generation, and multilingual support, which simplifies the development setup.

Content is written in Markdown, and the Tera template engine is used to freely customize the structure and design of the website. It is well-suited for quickly building and deploying various types of websites, including blogs, portfolios, and documentation sites.

## Themes

Zola offers a wide range of themes for different kinds of websites. You can explore more themes on the official themes page.

* Official Themes List: https://www.getzola.org/themes/

## Shortcodes

[Shortcodes](https://www.getzola.org/documentation/content/shortcodes/) are a feature used within Markdown content to insert complex HTML or handle repetitive tasks easily. You can define custom shortcodes by creating template files in the `./templates/shortcodes/` directory.

### Video Service

* [youtube](./shortcodes/video_service/youtube.html): `{{ youtube(id='dCKeXuV...') }}`
* [vimeo](./shortcodes/video_service/vimeo.html): `{{ vimeo(id='123456789') }}`
* [asciinema](./shortcodes/video_service/asciinema.html): `{{ asciinema(id='123456') }}`

### Code & Diagram

* [mermaid](./shortcodes/code_diagram/mermaid.html): `{{ mermaid() }}`
* [gist](./shortcodes/code_diagram/gist.html): `{{ gist(username='username', id='gistid') }}`

### Map Service

* [google_map](./shortcodes/map_service/google_map.html): `{{ google_map(api_key='YOUR_API_KEY', query='Tokyo Tower') }}`
* [kakao_map](./shortcodes/map_service/kakao_map.html): `{{ kakao_map(api_key='YOUR_KAKAO_API_KEY', lat='37.566826', lng='126.978656') }}`
* [naver_map](./shortcodes/map_service/naver_map.html): `{{ naver_map(client_id='YOUR_CLIENT_ID', lat='37.3595704', lng='127.105399') }}`

### Social Media

* [x_share](./shortcodes/social_media/x_share.html): `{{ x_card(url='https://example.com', text='Check out this awesome post!') }}`
* [facebook_share](./shortcodes/social_media/facebook_share.html): `{{ facebook_card(url='https://example.com', quote='Check out this awesome post!') }}`

## Sub Commands

This is a list of unofficial subcommands.

* `zola new`: https://gitlab.com/bemyak/zola-new

## Tools

* [obsidian-zola](https://github.com/ppeetteerrs/obsidian-zola): A no-brainer solution to turning your Obsidian PKM into a Zola site.
* [zola-plandalf](https://github.com/plandalf/zola-plandalf): Tera components for a Buy button, an inline checkout and a countdown timer. Needs Zola 0.23 or later and a Plandalf account.
