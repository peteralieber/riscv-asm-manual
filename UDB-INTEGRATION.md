# Unified Database Integration

This document explains how the RISC-V Assembly Manual has been converted to use the RISC-V Unified Database for content generation.

## Overview

The RISC-V Assembly Manual now integrates with the [RISC-V Unified Database (UDB)](https://github.com/riscv/riscv-unified-db) to automatically generate reference material from the canonical source of truth for RISC-V architecture specifications.

## Architecture

### Components

1. **ext/riscv-unified-db/**: Git submodule containing the Unified Database
   - Contains machine-readable YAML files defining instructions, CSRs, extensions
   - Includes Ruby gems for parsing and accessing the database
   - Provides the authoritative source for all RISC-V specification data

2. **Gemfile**: Ruby dependencies
   - References UDB Ruby gems from the submodule
   - Includes asciidoctor for document generation
   - Manages all Ruby dependencies via Bundler

3. **Rakefile**: Build automation
   - Defines tasks for generating content from UDB
   - Uses UDB resolver to access architecture data
   - Processes ERB templates to create AsciiDoc fragments

4. **templates/**: ERB templates
   - `registers.adoc.erb`: Generates register reference tables
   - `instructions.adoc.erb`: Generates instruction reference
   - Templates can access full UDB data via Ruby API

5. **gen/**: Generated content (auto-created)
   - Contains AsciiDoc fragments generated from templates
   - Regenerated on each build
   - Should not be committed to git

6. **src/**: Source documents
   - Main manual source files
   - Can include generated content via AsciiDoc include directives
   - Combines static prose with generated reference material

## Build Process

The build process follows this flow:

```
make build
  └─> make generate-content
       ├─> bundle install (installs Ruby dependencies)
       └─> rake generate (generates content from UDB)
            ├─> Loads UDB gems
            ├─> Resolves architecture configuration
            ├─> Processes ERB templates
            └─> Writes AsciiDoc fragments to gen/
  └─> make build-docs
       ├─> asciidoctor-pdf (builds PDF)
       └─> asciidoctor (builds HTML)
```

## Benefits of UDB Integration

1. **Single Source of Truth**: All instruction and register data comes from the official RISC-V Unified Database

2. **Automatic Updates**: When UDB is updated (via submodule update), the manual automatically reflects the latest specifications

3. **Consistency**: Ensures consistency with other RISC-V documentation that uses the same database

4. **Maintainability**: Reduces manual maintenance of instruction tables and register lists

5. **Extensibility**: Easy to add new generated content by creating new templates

## Usage Examples

### Generating Content

Generate all content from UDB:
```bash
make generate-content
```

Or use Rake directly:
```bash
bundle exec rake generate      # Generate all
bundle exec rake gen:registers # Generate only registers
bundle exec rake gen:instructions # Generate only instructions
```

### Adding New Generated Content

To add a new section generated from UDB:

1. Create a template in `templates/your-section.adoc.erb`
2. Add a task in `Rakefile`:
   ```ruby
   desc "Generate your section from UDB"
   task :your_section => GEN_DIR.to_s do
     cfg_arch = $resolver.cfg_arch_for("_")
     # Access UDB data via cfg_arch
     # ... generate content ...
   end
   ```
3. Include the generated file in your source document:
   ```asciidoc
   include::../gen/your-section_generated.adoc[]
   ```

### Accessing UDB Data in Templates

In ERB templates, you have access to the full UDB API:

```ruby
<% cfg_arch = $resolver.cfg_arch_for("_") %>
<% cfg_arch.instructions.each do |inst| %>
  - <%= inst.name %>: <%= inst.long_name %>
<% end %>
```

## Migration Notes

The conversion from static to generated content is incremental:

- ✅ Build infrastructure (Gemfile, Rakefile, Makefile updates)
- ✅ Basic register reference generation
- ✅ Basic instruction reference generation
- ⏳ Detailed instruction documentation
- ⏳ CSR reference
- ⏳ Directive reference
- ⏳ Full integration with existing prose

Future work will continue migrating static content to UDB-generated content.

## Development

### Prerequisites

- Ruby >= 3.2
- Bundler gem
- Git (for submodules)

### Setup

```bash
git clone --recurse-submodules https://github.com/riscv-non-isa/riscv-asm-manual.git
cd riscv-asm-manual
bundle install
```

### Testing

Verify the build works:
```bash
make clean
make build
```

Check generated content:
```bash
ls -la gen/
```

## References

- [RISC-V Unified Database](https://github.com/riscv/riscv-unified-db)
- [UDB Documentation](https://github.com/riscv/riscv-unified-db/tree/main/doc)
- [UDB Ruby API](https://riscv.github.io/riscv-unified-db/)
