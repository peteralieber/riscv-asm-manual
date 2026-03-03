# frozen_string_literal: true

require "pathname"
require "erb"
require "fileutils"

$root = Pathname.new(__dir__).realpath
$udb_root = $root / "ext" / "riscv-unified-db"

# Load UDB libraries
require "udb/resolver"
$resolver = Udb::Resolver.new($udb_root)

# Directories
GEN_DIR = $root / "gen"
TEMPLATES_DIR = $root / "templates"
SRC_DIR = $root / "src"

directory GEN_DIR.to_s

namespace :gen do
  desc "Generate register tables from UDB"
  task :registers => GEN_DIR.to_s do
    puts "Generating register tables from Unified Database..."

    cfg_arch = $resolver.cfg_arch_for("_")

    template_file = TEMPLATES_DIR / "registers.adoc.erb"
    output_file = GEN_DIR / "registers_generated.adoc"

    if template_file.exist?
      erb = ERB.new(File.read(template_file), trim_mode: "-")
      erb.filename = template_file.to_s

      File.write(output_file, erb.result(binding))
      puts "Generated: #{output_file}"
    else
      puts "Warning: Template not found: #{template_file}"
    end
  end

  desc "Generate instruction tables from UDB"
  task :instructions => GEN_DIR.to_s do
    puts "Generating instruction tables from Unified Database..."

    cfg_arch = $resolver.cfg_arch_for("_")
    instructions = cfg_arch.possible_instructions

    template_file = TEMPLATES_DIR / "instructions.adoc.erb"
    output_file = GEN_DIR / "instructions_generated.adoc"

    if template_file.exist?
      erb = ERB.new(File.read(template_file), trim_mode: "-")
      erb.filename = template_file.to_s

      File.write(output_file, erb.result(binding))
      puts "Generated: #{output_file}"
    else
      puts "Warning: Template not found: #{template_file}"
    end
  end

  desc "Generate all content from UDB"
  task :all => [:registers, :instructions] do
    puts "All content generated successfully!"
  end
end

desc "Generate all content from Unified Database"
task :generate => "gen:all"

task :default => :generate
