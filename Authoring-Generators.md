# Overview

This page describes the process required to create a custom generator.
The required steps can be summarized to:

1. Decide on plugin programming language (e.g. Kotlin or [Java](https://github.com/samtkit/example-java-plugin))
2. Decide on transport technology (e.g. official SAMT HTTP or a [custom transport protocol](https://github.com/samtkit/core/wiki/Authoring-Transport-Protocols))
3. Create SAMT plugin with new generator
4. Release SAMT plugin

# Prerequisites

All you need to get started with writing your own SAMT generator is a working Java or Kotlin development environment.
SAMT is built and tested against Java 17, we recommend targeting a modern JVM version.
This guide will use Kotlin for the example code, but the same principles apply to Java or any other JVM language as well.
An example of a generator written in Java can be found at [samtkit/example-java-plugin](https://github.com/samtkit/example-java-plugin).

# Writing the Generator

New generators can be created by implementing the [Generator](https://docs.samt.tools/public-api/tools.samt.api.plugin/-generator/index.html) interface and overriding the `name` field and `generate` method.
For the purposes of this example, we will create a generator that creates a markdown file containing a list of all the declared enums in the SAMT project.
This can be achieved by iterating over all the provided SAMT packages and accessing the list of declared enums.
Once the output has been generated, it must be returned as a list of [CodegenFile](https://docs.samt.tools/public-api/tools.samt.api.plugin/-codegen-file/index.html) objects.

```kotlin
package org.example

import tools.samt.api.plugin.CodegenFile
import tools.samt.api.plugin.Generator
import tools.samt.api.plugin.GeneratorParams

object EnumMarkdownGenerator : Generator {
    override val name: String = "enum-markdown-generator"

    override fun generate(params: GeneratorParams): List<CodegenFile> {
        // extract all declared enums
        val enums = params.packages.flatMap { it.enums }

        // create the markdown file
        val markdown = buildString {
            appendLine("# Enums")
            appendLine()
            // We simply generate a flat list of enums, completely ignoring their SAMT package
            // Alternatively, qualifiedName would include the package, but we ignore it here for simplicity
            enums.forEach { enum ->
                appendLine("## ${enum.name}")
                appendLine()
                enum.values.forEach { value ->
                    appendLine("- ${value.name}")
                }
                appendLine()
            }
        }

        // Construct generated file, this will be placed in the configured "out" directory
        val output = CodegenFile(
            name = "enums.md",
            content = markdown
        )
        return listOf(output)
    }
}
```

# Running the generator

When developing a custom generator, you'll want to test it locally.
This can be done by adding the required 

You can however create a new project, include SAMT as a dependency and manually execute the generator that way.
This approach, even though it works, is rather cumbersome and will be improved in the future.

```kotlin
fun main() {
    val (configuration ,_) = CliConfigParser.readConfig(command.file, controller) ?: return

    if (configuration.source.notExists() || !configuration.source.isDirectory()) {
        controller.reportGlobalError("Source path '${configuration.source.toUri()}' does not point to valid directory")
        return
    }

    val sourceFiles = collectSamtFiles(configuration.source.toUri()).readSamtSource(controller)

    if (controller.hasErrors()) {
        return
    }

    // attempt to parse each source file into an AST
    val fileNodes = buildList {
        for (source in sourceFiles) {
            val context = controller.getOrCreateContext(source)
            val tokenStream = Lexer.scan(source.content.reader(), context)

            if (context.hasErrors()) {
                continue
            }

            val fileNode = try {
                Parser.parse(source, tokenStream, context)
            } catch (e: DiagnosticException) {
                // error message is added to the diagnostic console, so it can be ignored here
                continue
            }

            add(fileNode)
        }
    }

    // if any source files failed to parse, exit
    if (controller.hasErrors()) {
        return
    }

    // build up the semantic model from the AST
    val model = SemanticModel.build(fileNodes, controller)

    // if the semantic model failed to build, exit
    if (controller.hasErrors()) {
        return
    }

    if (configuration.generators.isEmpty()) {
        controller.reportGlobalInfo("No generators configured, did you forget to add a 'generators' section to the 'samt.yaml' configuration?")
        return
    }

    Codegen.registerGenerator(KotlinTypesGenerator)
    Codegen.registerGenerator(KotlinKtorProviderGenerator)
    Codegen.registerGenerator(KotlinKtorConsumerGenerator)
    Codegen.registerTransportParser(HttpTransportConfigurationParser)

    for (generatorConfig in configuration.generators) {
        val files = Codegen.generate(model, generatorConfig, controller)
        try {
            OutputWriter.write(generatorConfig.output, files)
        } catch (e: IOException) {
            controller.reportGlobalError("Failed to write output for generator '${generatorConfig.name}': ${e.message}")
        }
    }
}
```

# Publishing Your Plugin

> **_DISCLAIMER:_** As currently implemented, there is no way to load your own generator into the SAMT CLI.
This feature hasn't been implemented yet, but will possible in the future.

