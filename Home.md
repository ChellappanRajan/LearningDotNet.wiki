After Installing dot net core.You may get below error.

`Invalid input switch:`
  `-t`
  `web`
`Run dotnet new --help for usage information.`
`See https://aka.ms/dotnet-install-templates to learn how to install additional template packs.`


This occurs when you attempt to create a template for a framework, and the templates for that framework are not installed. For example if you install .NET Core 2.0, and try to create a 1.1 project. To resolve this you can install the 1.1 templates with one, or more, of the commands below.

**To install 1.1 web templates**

`dotnet new -i Microsoft.DotNet.Web.ProjectTemplates.1.x::1.0.0-*`