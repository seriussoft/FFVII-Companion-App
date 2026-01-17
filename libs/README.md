# Tactical-Zodiac:  https://github.com/SeriusSoft/Tackical-Zodiac

## Intro
Any Compiled libraries (and their proper intellisense DOCXml, JDocXML, etc files to ensure proper usage).

## ToC
- [Beginning](#tactical-zodiac)
- [Introduction](#intro)
- [ToC - Table of Contents](#toc)
- [Library Instructions](#instructions)
  - [Preferred Library Directory Structure](#instructions---preferred-library-directory-structure)
  - [Shared Library Dependencies](#instructions---shared-library-dependencies)
  - [Multiple Dependency Versions Across Entire Product](#instructions---multiple-dependency-versions-across-entire-product)
- [To Be Continued ...](#to-be-continued)
- 
- [eof](#eof)

## Instructions
Separate your libraries by what part of the app will be using them. Keep the requisite parts together where possible.

### Instructions - Preferred Library Directory Structure:

````md
  libs/
    Compiled/
      Client/
        .. Client Libraries Go Here
      Server/
        .. Server Libraries Go Here
      Shared/
        .. Shared Libraries Go Here
      
    Scripts/
      TS/
        .. TypeScript Scripts Go Here ..
      JS/
        .. JavaScript Scripts Go Here ..
      PowerShell/
        .. Powershell Scripts Go Here ..
      Bash/
        .. Bash Scripts Go Here ..
      CMD/
        .. Batch File Scripts Go Here ..

````

### Instructions - Shared Library Dependencies

If a dependent (library, stylesheet, script, project file, etc) is using the latest version of some dependency, it's OK to put that dependency higher up to be shared across other Libraries (keep size down). However, you need to place a md file (named as `{my-library.extension}.md` that indicates which file(s)/libraries are dependent upon it and that way, if another file needs to use the latest version (i.e. inclusionary version agnostic) it can include its listing within said file, too.

Example: 
  Markdown File: `{root}/libs/Dependencies/Compiled/Shared/SeriusSoft.nTools.nReflection.dll.md`
  Contents: 
  ````md
    library-dependency:
      `{root}/libs/Dependencies/Compiled/Shared/SeriusSoft.nTools.nReflection.dll`
    dependent-libraries:
      `{root}/libs/Compiled/Shared/SeriusSoft.nTools.MVVMBlazorComponents`
    dependent-projects:
      `{root}/src/{my-project}/{my-project}.Client.csproj`
      `{root}/src/{my-project}/{my-project}.Server.csproj`
      `{root}/src/{my-project}/{my-project}.Shared.csproj`
    dependent-others:
      `{root}/builders/{my-project}-build-process.ps1`
      `{root}/rss/styles/some-compiled-scss-file-that-pulls-image-or-script-or-css-bits-from-SeriusSoft.nTools.nReflection.dll-like-icons.integrated-styles.scss`  
  ````
### Instructions - Multiple Dependency Versions Across Entire Product:

However, if using the same library dependency as another library (or project, even) and you require a specific version, you have 2 alternatives:
1. Keep your dependency library/dll in the same directory as your project/library that depends on it, thereby ignoring the above example, and you could then hint in either a similarly named file about the specific version and its dependent, but said markdown file would NOT be necessary...
2. Add the version number to the dll file's, keep the markdown file name the same (exclude the version number addition), and update the contents of the file by adding one more parent structure like so:

Example: 
  Markdown File: `{root}/libs/Dependencies/Compiled/Shared/SeriusSoft.nTools.nReflection.dll.md`
  Contents:
  ````md
    library-dependency:
      `{root}/libs/Dependencies/Compiled/Shared/SeriusSoft.nTools.nReflection.dll`
    dependency-versions:
      4.0.200.18
      4.0.256.31

    library-dependency-4.0.200.18:
        `{root}/libs/Dependencies/Compiled/Shared/SeriusSoft.nTools.nReflection.4.0.200.18.dll`
      dependent-libraries:
        `{root}/libs/Compiled/Shared/SeriusSoft.nTools.MVVMBlazorComponents`
      dependent-projects:
        `{root}/src/{my-project}/{my-project}.Client.csproj`
        `{root}/src/{my-project}/{my-project}.Server.csproj`
        `{root}/src/{my-project}/{my-project}.Shared.csproj`
      dependent-others:
        `{root}/builders/{my-project}-build-process.ps1`
        `{root}/rss/styles/some-compiled-scss-file-that-pulls-image-or-script-or-css-bits-from-SeriusSoft.nTools.nReflection.dll-like-icons.integrated-styles.scss`

    library-dependency-4.0.256.31:
      dependent-libraries:
        `{root}/libs/Compiled/Shared/SeriusSoft.SQLTools.ERM.dll`
      dependent-projects:
      dependent-others:
        `{root}/builders/{my-project}-build-process.ps1`
  ```` 

## To Be Continued...:



<a name="eof"/>
