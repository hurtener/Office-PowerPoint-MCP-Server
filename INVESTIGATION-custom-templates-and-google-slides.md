# Investigation: Custom Organization Templates & Google Slides Compatibility

## Question 1: How difficult would it be to allow users to pass their own organization templates for 100% configurability?

### Current Architecture Assessment

The system already has a solid foundation for custom templates:

| Component | Current State | Extensibility |
|-----------|--------------|---------------|
| Template format | JSON-based (`slide_layout_templates.json`, 105KB) | Well-structured, documented schema |
| Template loading | `load_slide_templates()` accepts custom file paths | Already parameterized |
| Template search | `PPT_TEMPLATE_PATH` env var supported | Multi-path support exists |
| .pptx templates | `create_presentation_from_template()` loads .pptx files | Already functional |
| Color schemes | 8 predefined schemes in JSON | Easily extensible dict structure |
| Typography | 5 predefined typography styles | Same extensible pattern |
| Template manager | `EnhancedTemplateManager` class | Constructor accepts custom path |

### What Exists Today

1. **JSON Template System** (`slide_layout_templates.json`): 23+ templates with a well-defined schema covering elements (text, shape, image, table, chart), positioning, styling, backgrounds, color schemes, and typography.

2. **Template Path Configuration** (`ppt_mcp_server.py:35-66`): The `get_template_search_directories()` function already reads `PPT_TEMPLATE_PATH` environment variable and supports multiple search directories.

3. **.pptx Template Loading** (`utils/presentation_utils.py:33-58`): `create_presentation_from_template(template_path)` already opens .pptx/.potx files as base presentations, inheriting their slide masters, layouts, themes, and fonts.

4. **Slide Master Access** (`tools/master_tools.py`): The `manage_slide_masters` tool can list masters, get layouts, and inspect placeholders from any loaded presentation.

### What Would Need to Be Built

#### Phase 1: Custom JSON Template Loading (Low Difficulty)

**Effort: ~200-300 lines of code changes across 3-4 files**

Changes needed:

1. **New MCP tool: `register_custom_templates`** — Accepts a path to a user's JSON template file and merges it with the built-in templates at runtime.
   - File: `tools/template_tools.py` (new tool function)
   - File: `utils/template_utils.py` (template merge logic in `EnhancedTemplateManager`)

2. **Template merge logic** — The `EnhancedTemplateManager` needs a method to merge user templates into its `templates_data` dict without overwriting built-ins (or optionally allowing overrides).

3. **Template JSON schema validation** — Validate user-submitted JSON against the expected schema before loading. This prevents runtime crashes from malformed templates.
   - File: `utils/validation_utils.py` (new validation function)

4. **Template hot-reload** — Allow re-loading templates without restarting the server.

**Why it's low difficulty**: The `EnhancedTemplateManager.__init__()` already accepts a `template_file_path` parameter. The internal data structure is a plain dict. Merging two dicts of templates is straightforward. The template format is already well-structured JSON with consistent element schemas.

#### Phase 2: Custom Color Schemes & Typography (Low Difficulty)

**Effort: ~100-150 lines of code**

1. **New MCP tool: `register_custom_color_scheme`** — Accepts a scheme name and RGB values for: primary, secondary, accent1, accent2, light, text, gradient_start, gradient_end.

2. **New MCP tool: `register_custom_typography`** — Accepts font family names for title, subtitle, body, and accent roles.

3. Both would merge into the existing `color_schemes` and `typography_styles` dicts in `templates_data`.

**Why it's low difficulty**: Color schemes are simple dicts of `{role: [r, g, b]}`. Typography styles are `{role: font_family_name}`. The existing code in `get_color_from_scheme()` (`template_utils.py:532-550`) and `get_font_settings()` (`template_utils.py:553-577`) already look up schemes by name from the dict, so any new entry is automatically available.

#### Phase 3: Full Organization Branding Package (Medium Difficulty)

**Effort: ~400-500 lines of code**

1. **New MCP tool: `load_organization_brand`** — Accepts a brand package (JSON or directory) containing:
   - Custom color schemes (primary, secondary, accent colors)
   - Custom fonts (font files or system font names)
   - Custom logo (image file path)
   - Custom slide templates (JSON definitions)
   - Default background styles

2. **Brand inheritance system** — Templates reference brand tokens (`@brand.primary`, `@brand.title_font`) instead of hardcoded values. At render time, these resolve to the active brand's values.

3. **Template export tool** — Export the current slide as a reusable template definition (reverse-engineer element positions, styles, and content structure into JSON).

**Why it's medium difficulty**: The token/variable system for brand references would require a resolution pass through template elements before rendering. This is a new pattern that doesn't exist today, but it's conceptually simple (string replacement in a dict tree).

#### Phase 4: Visual Template Builder (High Difficulty)

**Effort: ~1000+ lines, possibly a separate companion tool**

1. **Template preview generation** — Generate PNG thumbnails of templates for user selection.
2. **Interactive template editor** — A companion web UI or CLI wizard for building templates visually.
3. **Template marketplace/sharing** — Import/export templates as packages.

**Why it's high difficulty**: This goes beyond the MCP server's scope and requires UI development.

### Recommended Implementation Path

```
Phase 1 (JSON template loading)     → Immediate, high value
Phase 2 (Custom colors/typography)  → Immediate, high value
Phase 3 (Brand packages)            → Next iteration
Phase 4 (Visual builder)            → Future roadmap
```

**Phases 1 + 2 combined** would give users ~80% of the configurability they need with minimal code changes. The JSON template format is already powerful enough to define any slide layout.

### Concrete Example: What a User's Custom Template Would Look Like

```json
{
  "metadata": {
    "version": "1.0",
    "organization": "Acme Corp",
    "author": "Design Team"
  },
  "color_schemes": {
    "acme_brand": {
      "primary": [0, 82, 136],
      "secondary": [255, 255, 255],
      "accent1": [0, 169, 224],
      "accent2": [255, 198, 0],
      "light": [245, 245, 245],
      "text": [51, 51, 51],
      "gradient_start": [0, 169, 224],
      "gradient_end": [0, 82, 136]
    }
  },
  "typography_styles": {
    "acme_style": {
      "title": "Montserrat",
      "subtitle": "Montserrat Light",
      "body": "Open Sans",
      "accent": "Montserrat Bold"
    }
  },
  "templates": {
    "acme_title_slide": {
      "name": "Acme Title Slide",
      "description": "Official Acme Corp title slide",
      "layout_type": "title",
      "background": {
        "type": "gradient",
        "gradient_type": "diagonal",
        "color_start": "primary",
        "color_end": "secondary"
      },
      "elements": [
        {
          "type": "image",
          "role": "logo",
          "position": {"left": 0.5, "top": 0.3, "width": 2.0, "height": 1.0},
          "default_path": "/templates/acme-logo.png"
        },
        {
          "type": "text",
          "role": "title",
          "position": {"left": 1.0, "top": 2.0, "width": 8.0, "height": 1.5},
          "placeholder_text": "Presentation Title",
          "styling": {
            "font_type": "title",
            "font_size": "dynamic",
            "color_role": "text",
            "alignment": "center",
            "bold": true
          }
        }
      ]
    }
  }
}
```

### Difficulty Rating: LOW to MEDIUM

The existing architecture makes this straightforward. The JSON template system, parameterized loading, and dict-based color/typography schemes mean most of the extension points already exist. The main work is adding MCP tool endpoints, merge logic, and validation.

---

## Question 2: How difficult would it be to make it compatible with Google Slides and their themes?

### Fundamental Differences

| Aspect | PowerPoint (.pptx) | Google Slides |
|--------|-------------------|---------------|
| **Format** | Office Open XML (ZIP of XML files) | Google's proprietary JSON format |
| **API** | python-pptx (local file manipulation) | Google Slides API (REST, cloud-based) |
| **Authentication** | None (local files) | OAuth 2.0 / Service Account |
| **Themes** | Slide masters + theme XML (.thmx) | Built-in themes + custom via API |
| **Fonts** | Embedded or system fonts | Google Fonts subset |
| **Color schemes** | Theme colors in XML | ThemeColorPair in API |
| **Shapes** | EMU-based positioning | EMU-based positioning (compatible!) |
| **Charts** | Embedded Excel data | Sheets-linked or embedded |
| **Transitions** | Full OOXML transition types | Limited set via API |

### Three Possible Approaches

#### Approach A: PPTX-to-Google-Slides Import (Low-Medium Difficulty)

Google Drive API can import .pptx files and convert them to Google Slides format.

**How it works:**
1. Generate the .pptx file using the existing system (no changes needed)
2. Upload to Google Drive using the Drive API with `mimeType: 'application/vnd.google-apps.presentation'`
3. Google handles the conversion

**Pros:**
- Minimal code changes (~100-200 lines for a new `export_to_google_slides` tool)
- Leverages existing generation pipeline
- No need to understand Google Slides theme internals

**Cons:**
- Conversion fidelity is imperfect (gradients, custom fonts, and advanced effects may not translate perfectly)
- Requires Google API credentials setup
- Some visual differences between the PowerPoint and Google Slides versions
- Dependent on Google's conversion quality (which is generally good for standard elements but lossy for advanced features)

**Estimated fidelity:** ~85-90% for standard layouts, ~60-70% for advanced effects (gradients, shadows, custom shapes).

#### Approach B: Native Google Slides API Backend (High Difficulty)

Build a parallel generation backend that creates presentations directly via the Google Slides API.

**How it works:**
1. Create an abstraction layer over the current python-pptx calls
2. Implement a Google Slides API backend alongside it
3. Template definitions translate to Google Slides API requests
4. User chooses output format (PowerPoint or Google Slides)

**What this requires:**

1. **Google Slides API client** (~300-400 lines):
   - OAuth2 / service account authentication
   - Presentation CRUD operations
   - Slide creation and manipulation
   - Shape, text box, image, table, chart creation

2. **Theme translation layer** (~500-700 lines):
   - Map PowerPoint color schemes → Google Slides `ThemeColorType`
   - Map font names → Google Fonts equivalents
   - Map positioning (both use EMU, so this is actually easy)
   - Map backgrounds (gradients need special handling)
   - Map text formatting (mostly compatible)

3. **Template renderer for Google Slides** (~600-800 lines):
   - Re-implement `EnhancedTemplateManager.apply_enhanced_slide_template()` for Google's API
   - Handle batch requests (Google Slides API is batch-oriented)
   - Image upload via Drive API

4. **New MCP tools** (~200-300 lines):
   - `create_google_presentation`
   - `save_to_google_drive`
   - `apply_google_theme`
   - Authentication setup tools

**Total: ~1,600-2,200 lines of new code + new dependency (google-api-python-client)**

**Pros:**
- Full native fidelity
- Real-time collaboration features (Google Slides' strength)
- Direct theme application

**Cons:**
- Massive development effort
- Ongoing maintenance burden (two backends)
- Google API rate limits and quotas
- Authentication complexity for end users

#### Approach C: Theme Translation Layer (Medium Difficulty)

Focus specifically on making *themes* (color schemes, fonts, backgrounds) portable between PowerPoint and Google Slides, without building a full parallel backend.

**How it works:**
1. Define a universal theme format that maps to both PowerPoint and Google Slides
2. Export PowerPoint themes → Google Slides theme format (and vice versa)
3. Import Google Slides themes into the template system

**What this requires:**

1. **Google Slides theme parser** (~200-300 lines):
   - Fetch theme from a Google Slides presentation via API
   - Extract colors, fonts, backgrounds
   - Convert to the system's internal color_scheme/typography format

2. **Theme export for Google Slides** (~200-300 lines):
   - Convert internal color schemes to Google Slides ThemeColorPair format
   - Map fonts to closest Google Fonts equivalents
   - Generate Google Slides API requests to apply the theme

3. **New MCP tools** (~150 lines):
   - `import_google_slides_theme`
   - `export_theme_for_google_slides`

**Total: ~550-750 lines of new code**

### Google Slides Theme Mapping Details

The key mappings between the two systems:

```
PowerPoint color_schemes      →  Google Slides ThemeColorType
───────────────────────────────────────────────────────────────
primary                       →  ACCENT1 or DARK1
secondary                     →  DARK2
accent1                       →  ACCENT1
accent2                       →  ACCENT2
light                         →  LIGHT1
text                          →  TEXT1
gradient_start/gradient_end   →  No direct equivalent (background image)
```

```
PowerPoint fonts              →  Google Slides fonts
───────────────────────────────────────────────────────────────
Segoe UI                      →  Open Sans / Roboto
Segoe UI Light                →  Open Sans Light / Roboto Light
Times New Roman               →  Times New Roman (available)
Arial                         →  Arial (available)
Montserrat                    →  Montserrat (available in Google Fonts)
Custom/embedded fonts         →  ⚠️ No equivalent (fallback needed)
```

### Compatibility Challenges

1. **Gradients**: PowerPoint supports XML-defined gradients natively. Google Slides has limited gradient support via the API — complex gradients would need to be rasterized as background images.

2. **Custom Fonts**: PowerPoint can embed fonts in the file. Google Slides only supports Google Fonts. A font mapping table would be needed for fallbacks.

3. **Advanced Effects**: Shadows, glows, 3D effects — Google Slides API supports a subset. Some effects would be lost or approximated.

4. **Charts**: PowerPoint charts use embedded Excel data. Google Slides charts link to Google Sheets. The data model is fundamentally different.

5. **Transitions/Animations**: Google Slides API has very limited transition support compared to PowerPoint.

### Recommended Approach

```
Start with Approach A (PPTX import)  → Immediate, practical
Add Approach C (Theme translation)   → Next iteration
Consider Approach B (Full backend)   → Only if there's strong demand
```

**Approach A** gives users Google Slides compatibility today with minimal effort. The .pptx → Google Slides conversion handles ~85-90% of standard layouts correctly. Combined with **Approach C**, users could ensure their brand colors and fonts match across both platforms.

### Difficulty Rating: MEDIUM to HIGH

- **Approach A (PPTX import)**: LOW difficulty, ~85% fidelity
- **Approach C (Theme translation)**: MEDIUM difficulty, themes match well
- **Approach B (Full native)**: HIGH difficulty, full fidelity but major effort

The biggest challenge isn't code complexity — it's the **impedance mismatch** between two fundamentally different presentation systems. PowerPoint is a local file format; Google Slides is a cloud API. This affects authentication, real-time collaboration, asset management (images, fonts), and the overall user workflow.

---

## Summary

| Feature | Difficulty | LOC Estimate | Impact |
|---------|-----------|-------------|--------|
| Custom JSON templates | Low | 200-300 | High — 80% of configurability |
| Custom colors & fonts | Low | 100-150 | High — brand consistency |
| Organization brand packages | Medium | 400-500 | High — enterprise use case |
| Google Slides via PPTX import | Low-Medium | 100-200 | Medium — practical compatibility |
| Google Slides theme translation | Medium | 550-750 | Medium — visual consistency |
| Native Google Slides backend | High | 1,600-2,200 | High — but major commitment |

**Bottom line**: Custom organization templates are very achievable with the current architecture — the extension points largely exist already. Google Slides compatibility is feasible starting with the PPTX import approach, but full native support is a significant undertaking.
