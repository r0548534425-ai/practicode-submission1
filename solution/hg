using System;
using System.CommandLine;
using System.CommandLine.Builder;
using System.CommandLine.Invocation;
using System.IO;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

class Program
{
    static async Task<int> Main(string[] args)
    {
        // ------------------ פקודת bundle ------------------
        var bundleCommand = new Command("bundle", "Bundle files to one file");

        // אפשרויות
        var languageOption = new Option<string>("--language", "Programming language (e.g., cs, py, js). Use 'all' for all files")
        {
            IsRequired = true
        };
        languageOption.AddAlias("-l");
        bundleCommand.AddOption(languageOption);

        var bundleOption = new Option<FileInfo>("--output", "Output bundle file") { IsRequired = true };
        bundleOption.AddAlias("-o");
        bundleCommand.AddOption(bundleOption);

        var noteOption = new Option<bool>("--note", "Include source note in bundle");
        noteOption.AddAlias("-n");
        bundleCommand.AddOption(noteOption);

        var sortOption = new Option<string>("--sort", () => "name", "Sort files by 'name' or 'type'");
        sortOption.AddAlias("-s");
        bundleCommand.AddOption(sortOption);

        var removeEmptyLinesOption = new Option<bool>("--remove-empty-lines", "Remove empty lines from source files");
        removeEmptyLinesOption.AddAlias("-r");
        bundleCommand.AddOption(removeEmptyLinesOption);

        var authorOption = new Option<string>("--author", "Author name to include in bundle");
        authorOption.AddAlias("-a");
        bundleCommand.AddOption(authorOption);

        // Handler
        bundleCommand.SetHandler((FileInfo output, bool note, string sort, bool removeEmptyLines, string author, string language) =>
        {
            // בדיקות תקינות
            if (string.IsNullOrEmpty(language))
            {
                Console.WriteLine("Error: Language cannot be empty.");
                return;
            }

            if (output == null)
            {
                Console.WriteLine("Error: Output file must be specified.");
                return;
            }

            if (sort != "name" && sort != "type")
            {
                Console.WriteLine("Warning: Sort must be 'name' or 'type'. Using default 'name'.");
                sort = "name";
            }

            // איסוף קבצים
            var files = Directory.GetFiles(Directory.GetCurrentDirectory(), "*.*", SearchOption.AllDirectories)
                                 .Where(f => !f.Contains(Path.DirectorySeparatorChar + "bin" + Path.DirectorySeparatorChar) &&
                                             !f.Contains(Path.DirectorySeparatorChar + "obj" + Path.DirectorySeparatorChar) &&
                                             !f.Contains(Path.DirectorySeparatorChar + "debug" + Path.DirectorySeparatorChar))
                                 .Where(f => language.Equals("all", StringComparison.OrdinalIgnoreCase)
                                             || f.EndsWith($".{language}", StringComparison.OrdinalIgnoreCase))
                                 .ToList();

            // מיון
            if (sort == "name")
                files.Sort();
            else // type
                files = files.OrderBy(f => Path.GetExtension(f).ToLower()).ThenBy(f => f).ToList();

            try
            {
                using (var writer = new StreamWriter(output.FullName, false, Encoding.UTF8))
                {
                    if (!string.IsNullOrEmpty(author))
                        writer.WriteLine($"// Created by: {author}");

                    if (note)
                        writer.WriteLine("// מקור הקוד: שם קובץ המקור ונתיב יחסי");

                    foreach (var file in files)
                    {
                        var lines = File.ReadAllLines(file);

                        if (removeEmptyLines)
                            lines = lines.Where(line => !string.IsNullOrWhiteSpace(line)).ToArray();

                        foreach (var line in lines)
                            writer.WriteLine(line);
                    }
                }

                Console.WriteLine($"Bundle created successfully: {output.FullName}");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Error writing bundle: {ex.Message}");
            }

        }, bundleOption, noteOption, sortOption, removeEmptyLinesOption, authorOption, languageOption);

        // ------------------ פקודת create-rsp ------------------
        var createRspCommand = new Command("create-rsp", "Create a response file for the bundle command");
        var rspFileOption = new Option<FileInfo>("--file", "Name of the response file to create") { IsRequired = true };
        createRspCommand.AddOption(rspFileOption);

        createRspCommand.SetHandler((FileInfo rspFile) =>
        {
            // קלט מהמשתמש
            Console.Write("Enter language (e.g., cs) or 'all': ");
            var language = Console.ReadLine()?.Trim();
            if (string.IsNullOrEmpty(language)) { Console.WriteLine("Error: Language cannot be empty."); return; }

            Console.Write("Enter output file name (with path if needed): ");
            var output = Console.ReadLine()?.Trim();
            if (string.IsNullOrEmpty(output)) { Console.WriteLine("Error: Output file must be specified."); return; }

            Console.Write("Include note? (true/false): ");
            var note = Console.ReadLine()?.Trim().ToLower() == "true";

            Console.Write("Sort by (name/type, default name): ");
            var sort = Console.ReadLine()?.Trim();
            if (string.IsNullOrEmpty(sort)) sort = "name";
            if (sort != "name" && sort != "type") { Console.WriteLine("Warning: Sort must be 'name' or 'type'. Using default 'name'."); sort = "name"; }

            Console.Write("Remove empty lines? (true/false): ");
            var removeEmptyLines = Console.ReadLine()?.Trim().ToLower() == "true";

            Console.Write("Author name: ");
            var author = Console.ReadLine()?.Trim();

            // בניית הפקודה
            var commandParts = new List<string> { "bundle" };
            commandParts.Add($"--language {language}");
            commandParts.Add($"--output \"{output}\"");
            if (note) commandParts.Add("--note");
            commandParts.Add($"--sort {sort}");
            if (removeEmptyLines) commandParts.Add("--remove-empty-lines");
            if (!string.IsNullOrEmpty(author)) commandParts.Add($"--author \"{author}\"");

            var finalCommand = string.Join(" ", commandParts);

            try
            {
                File.WriteAllText(rspFile.FullName, finalCommand);
                Console.WriteLine($"Response file created successfully: {rspFile.FullName}");
                Console.WriteLine($"Contents:\n{finalCommand}");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Error writing response file: {ex.Message}");
            }

        }, rspFileOption);

        // ------------------ Root command ------------------
        var rootCommand = new RootCommand("Command-line utility for bundling code");
        rootCommand.AddCommand(bundleCommand);
        rootCommand.AddCommand(createRspCommand);

        return await rootCommand.InvokeAsync(args);
    }
}
