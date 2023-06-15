# Prerequisites

All you need to get started with writing your own SAMT generator is a local installation of Java or Kotlin.
Make sure you have a reasonably recent version or you might get some errors.
This guide will use Kotlin for the example code, but the same principles apply to Java as well.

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
        val enums = mutableListOf<EnumType>()

        // extract all declared enums
        params.packages.forEach { pack ->
            pack.enums.forEach {
                declaredEnums += it
            }
        }

        // create the markdown file
        val markdown = buildString {
            appendLine("# Enums")
            appendLine()
            enums.forEach { enum ->
                appendLine("## ${enum.name}")
                appendLine()
                enum.values.forEach { value ->
                    appendLine("- ${value.name}")
                }
                appendLine()
            }
        }

        val output = CodegenFile(
            name = "enums.md",
            content = markdown
        )
        return listOf(output)
    }
}
```

# Running the generator

In its current implementation, there is no way to actually load the generator into the SAMT CLI.
The feature simply hasn't been implemented yet.

You can however create a new project, include SAMT as a dependency and manually execute the generator that way.
This approach, even though it works, is rather cumbersome and will be improved in the future.

```kotlin
TODO: show how to run SAMT as a library and include the generators
```
