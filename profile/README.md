<p align="center"><img src="https://raw.githubusercontent.com/go-ruby-xslt/brand/main/social/go-ruby-xslt.png" alt="go-ruby-xslt" width="640"></p>

<h1 align="center">go-ruby-xslt</h1>
<p align="center"><strong>A pure-Go XSLT 1.0 processor — Nokogiri::XSLT without libxslt, no cgo.</strong></p>

<p align="center">
  🌐 <a href="https://go-ruby-xslt.github.io">Website</a> ·
  📚 <a href="https://go-ruby-xslt.github.io/docs/">Documentation</a>
</p>

<p align="center">
  <a href="https://go-ruby-xslt.github.io/docs/"><img alt="Docs" src="https://img.shields.io/badge/docs-mkdocs--material-9B1C2E?style=flat-square"></a>
  <a href="https://github.com/go-ruby-xslt/xslt/blob/main/LICENSE"><img alt="License: BSD-3-Clause" src="https://img.shields.io/badge/license-BSD--3--Clause-blue?style=flat-square"></a>
  <img alt="Go 1.26.4+" src="https://img.shields.io/badge/go-1.26.4%2B-00ADD8?style=flat-square&logo=go&logoColor=white">
  <img alt="Coverage 100%" src="https://img.shields.io/badge/coverage-100%25-1a7f37?style=flat-square">
</p>

---

go-ruby-xslt is a pure-Go (no cgo) **XSLT 1.0 processor** — the deferred XSLT layer of Ruby's [Nokogiri](https://nokogiri.org). `Nokogiri::XSLT` is normally a C wrapper over **libxslt**; this module instead compiles and applies XSLT 1.0 stylesheets over the pure-Go XML DOM and XPath 1.0 engine of [go-ruby-nokogiri](https://github.com/go-ruby-nokogiri/nokogiri), so the whole transformation path is **CGO-free** and cross-compiles to every supported arch. `xslt.ParseString(stylesheetXML)` compiles a stylesheet once; `ss.Transform(doc, params)` returns a `*nokogiri.Document` result tree and `ss.Apply(doc, params)` returns the serialized string (honouring `xsl:output`) — mirroring Ruby's `Nokogiri::XSLT(ss).transform(doc)` / `.apply_to(doc)`. It is the XSLT backend for [go-embedded-ruby](https://github.com/go-embedded-ruby/ruby) (`rbgo`), built from scratch on go-ruby-nokogiri, but is a **standalone, reusable** Go module — a sibling of [go-ruby-regexp](https://github.com/go-ruby-regexp/regexp) (Onigmo), [go-ruby-erb](https://github.com/go-ruby-erb/erb) (ERB) and [go-ruby-nokogiri](https://github.com/go-ruby-nokogiri/nokogiri) (the DOM/XPath core it builds on). 100% coverage, `gofmt` + `go vet` clean, CI green across 6 arches and 3 OSes.

## Repositories

| Repo | What it is |
|------|------------|
| [**xslt**](https://github.com/go-ruby-xslt/xslt) | the library: a pure-Go XSLT 1.0 processor over go-ruby-nokogiri |
| [**docs**](https://github.com/go-ruby-xslt/docs) | MkDocs Material documentation, versioned with [mike], served at [/docs/](https://go-ruby-xslt.github.io/docs/) |
| [**go-ruby-xslt.github.io**](https://github.com/go-ruby-xslt/go-ruby-xslt.github.io) | the Hugo landing page |
| [**brand**](https://github.com/go-ruby-xslt/brand) | logos and brand assets |

## Principles

- **Pure Go, zero cgo.** Cross-compiles and embeds anywhere; a static binary by
  default, with no libxslt to link.
- **The XSLT backend for rbgo, reusable by anyone.** A standalone library built
  from scratch on go-ruby-nokogiri; `rbgo` binds it as a native module, the same
  pattern as go-ruby-regexp and go-ruby-erb.
- **Built on go-ruby-nokogiri.** The XPath 1.0 engine is not reimplemented — the
  processor drives go-ruby-nokogiri's DOM and XPath through its extension seam.
- **Standalone & reusable.** No dependency on the Ruby runtime; the dependency
  runs the other way.
- **100% test coverage** is the target, enforced as a CI gate.

## Status

**Complete — a full XSLT 1.0 processor.** Stylesheet parsing and compile; template rules (`match` / `name` / `priority` / `mode`) with conflict resolution by **import precedence → priority → document order**, built-in default templates and `xsl:apply-imports`; the instruction set (`apply-templates`, `call-template`, `value-of`, `for-each`, `if`, `choose` / `when` / `otherwise`); `xsl:sort`, `xsl:copy` / `copy-of`, `xsl:number`; `xsl:variable` / `xsl:param`, `xsl:key` + `key()`, `format-number()`; result-element construction (`element` / `attribute` / `text` / `comment` / `processing-instruction`, attribute-value templates) and `xsl:output` (xml / html / text). Validated by deterministic golden vectors drawn from the XSLT 1.0 spec plus a **differential oracle** against `Nokogiri::XSLT` (libxslt) where a new-enough Ruby is present — at 100% coverage, `gofmt` + `go vet` clean, CI green across the six 64-bit Go targets (amd64, arm64, riscv64, loong64, ppc64le, s390x) and three operating systems. It is bound into the [go-embedded-ruby](https://github.com/go-embedded-ruby/ruby) (`rbgo`) ecosystem as a native module.

BSD-3-Clause.

[mike]: https://github.com/jimporter/mike
