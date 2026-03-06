# JG WebKit Collection

The web framework layer of the JG .NET ecosystem. Two libraries that handle HTTP routing and template rendering for ASP.NET Core applications.

## Packages

| Package | Description | NuGet |
|---------|-------------|-------|
| [JG.WebKit.Router](https://github.com/jamesgober/dotnet-webkit-router) | Trie-based HTTP router. Compiled per-route execution chains, static/dynamic/hybrid routing, hot-reload, parameter constraints. | [![NuGet](https://img.shields.io/nuget/v/JG.WebKit.Router)](https://www.nuget.org/packages/JG.WebKit.Router) |
| [JG.WebKit.Views](https://github.com/jamesgober/dotnet-webkit-views) | Template engine. Compiled delegate rendering, layouts with sections, partials, loops, conditionals, asset helpers. | [![NuGet](https://img.shields.io/nuget/v/JG.WebKit.Views)](https://www.nuget.org/packages/JG.WebKit.Views) |

## How They Work Together

The router resolves which route matched. The view engine renders the response. They're independent — use the router without views for pure APIs, or views without the router in other contexts.

```csharp
// Register both
builder.Services.AddWebKitRouter(options => { ... });
builder.Services.AddWebKitViews(options => { ... });

// Use in pipeline
app.UseWebKitRouter();
```

A matched route's handler decides how to respond — JSON, rendered template, redirect, or anything else:

```csharp
app.MapRoute("GET", "/blog/{slug}", async (ctx, ct) =>
{
    var page = await db.GetPageBySlug(ctx.Match.Parameters["slug"]);
    var html = await viewEngine.RenderAsync("blog/post", new TemplateContext(page));
    return RouteResult.Html(html);
});
```

## Router Features

- Trie-based matching with O(1) average lookup
- Compiled execution chains (not middleware) with short-circuit evaluation
- Static, dynamic (via `IRouteProvider`), and hybrid routing
- Built-in constraints: `{id:int}`, `{slug}`, `{name:alpha}`, `{file:filename}`, `{code:regex(...)}`
- Route groups with shared prefixes and chain nodes
- Hot-reload via atomic trie swap
- Per-route metadata for template names, cache TTL, permissions

## Views Features

- `{{ variable }}` with HTML escaping, `{{{ raw }}}` for trusted content
- `{{> header }}`, `{{> header "dark" }}` — WordPress-style partials with variants
- `{{#if}}` / `{{#elseif}}` / `{{#else}}` with comparison operators
- `{{#each items as item }}` with loop index and empty fallback
- `{{#layout "main" }}` / `{{#section}}` / `{{#yield}}` — layout system
- `{{ asset "css/main.css" }}`, `{{ image "logo.png" }}` — configurable asset paths with CDN support
- Custom helpers: `{{ date value "format" }}`, `{{ truncate text 200 }}`
- Three rendering modes: file-based (dev), compiled (production), database-stored (CMS)

## Related Projects

- [JG .NET Library Collection](https://github.com/jamesgober/dotnet-collection) — The 11 core libraries
- [Service Template](https://github.com/jamesgober/dotnet-service-template) — Starter project with everything pre-wired
- [Essence CMS](https://github.com/artex-essence/essence) — CMS built on the full JG ecosystem

## Author

James Gober — [github.com/jamesgober](https://github.com/jamesgober)
