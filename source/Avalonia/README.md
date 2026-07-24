# CompiledBindings for Avalonia

The Avalonia adapter follows the same architecture as the original WPF, Xamarin, MAUI, UWP, and WinUI implementations. It reuses `CompiledBindings.Core`; it does not wrap Avalonia's native `CompiledBinding` and does not replace the Avalonia AXAML compiler.

## Installation

The preview package is published on [NuGet](https://www.nuget.org/packages/CompiledBindings.Avalonia/1.0.19.11-preview.1):

```sh
dotnet add package CompiledBindings.Avalonia --version 1.0.19.11-preview.1
```

This is a preview release. Pin the version while evaluating it and review the release notes before upgrading.

## Build pipeline

1. `CompiledBindings.Avalonia.targets` reads `@(AvaloniaXaml)` before `CoreCompile`.
2. `AvaloniaGenerateCodeTask` parses `x:Bind` and `x:Set` with the shared parser.
3. The task emits `.g.m.cs` files and an intermediate AXAML file without generator-only attributes.
4. Roslyn and Avalonia compile their normal inputs.
5. The shared `ProcessAssemblyTask` injects `InitializeAfterConstructor` into generated views.

## Usage

```xml
<Window
    xmlns="https://github.com/avaloniaui"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:mx="http://compiledbindings.com/x"
    xmlns:viewModels="using:MyApp.ViewModels"
    x:Class="MyApp.MainWindow"
    mx:DataType="viewModels:MainViewModel">

  <StackPanel>
    <TextBlock Text="{x:Bind Greeting}" />
    <TextBox Text="{x:Bind Name, Mode=TwoWay}" />
    <TextBlock Text="{x:Set SampleTitle}" />
  </StackPanel>
</Window>
```

The adapter supports the shared expression parser, `INotifyPropertyChanged`, Avalonia properties, generated namescopes, OneTime, OneWay, OneWayToSource, TwoWay, event bindings, converters, fallback values, target-null values, and `x:Set` expressions.

## Validation

- `AvaloniaTest` is an executable desktop sample using AXAML bindings.
- `CompiledBindings.Avalonia.Tests` compiles AXAML through the complete build pipeline and exercises generated bindings with Avalonia Headless.
- GitHub Actions builds the sample and runs the tests on every pull request.
