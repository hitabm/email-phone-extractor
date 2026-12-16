# Email and Phone Extractor

Email and Phone Extractor is a Java-based web crawler that discovers web pages,
classifies their text, and extracts email addresses and phone numbers. It uses
[crawler4j](https://github.com/yasserg/crawler4j) for crawling,
[jsoup](https://jsoup.org/) for HTML parsing,
[Naive Bayes Classifier](https://github.com/ptnplanet/Java-Naive-Bayes-Classifier)
for page classification, and Maven for dependency management.

> The current implementation is an experimental desktop/batch application.
> It is not a library or web service, and it uses local filesystem paths and
> fixed default settings.

## Features

- Crawls seed websites and follows in-domain and external links
- Crawls up to a configurable page limit and depth
- Honors `robots.txt` through crawler4j
- Skips common static and media file extensions
- Uses HTTPS pages as well as HTTP pages
- Stores crawled HTML and text in a synchronized queue
- Extracts email addresses, including addresses containing literal `[at]`
- Extracts phone number patterns with optional country prefixes
- Trains a Naive Bayes classifier from category-specific URL lists
- Prints the predicted category for crawled page text
- Appends extracted values to plain-text result files

## How It Works

1. `Program` creates a shared crawl queue, then starts the grabber and
   processor threads.
2. `Grabber` reads seed URLs and configures crawler4j.
3. `PageCrawler` visits HTML pages and adds their HTML and text to the shared
   queue.
4. When the queue reaches `queueSize`, the processor is notified.
5. `Processor` initializes the page classifier and then processes queued pages.
6. `PageClassifier` trains the classifier from configured training data and
   prints a category for each page text.
7. `EmailExtractor` and `PhoneNumberExtractor` scan queued HTML and append
   matches to local output files.
8. The queue is emptied, and the processor waits for more data.

## Requirements

- JDK 8 is the safest compatible choice for this Java 7-targeted project
- Apache Maven
- Internet access for crawling and classifier training URLs
- Permission to write the configured crawl and result directories

The project configures the Maven compiler source and target levels as Java 7.
Newer JDKs may require additional Maven compiler configuration or a Java 8
runtime.

## Installation

Clone the repository:

```bash
git clone https://github.com/hitabm/email-phone-extractor.git
cd email-phone-extractor
```

Compile the project:

```bash
mvn compile
```

Package it:

```bash
mvn package
```

Importing the project into IntelliJ IDEA or Eclipse as a Maven project is also
supported.

## Configuration

All primary settings are declared in
[`Variables.java`](src/main/java/ir/barasm/Variables.java):

| Setting | Default | Purpose |
| --- | --- | --- |
| `queueSize` | `10` | Number of queued pages required before processing starts |
| `maxPagesToFetch` | `300` | Maximum number of pages fetched by crawler4j |
| `maxDepthOfCrawling` | `10` | Maximum crawl depth |
| `numberOfCrawlers` | `7` | Number of concurrent crawler threads |
| `crawlStorageFolder` | `D:/CrawlFolder/` | Crawl state, seed file, training input, and result location |
| `seedsFile` | `seeds.txt` | File containing one seed URL per line |
| `extractedEmailsFile` | `emails.txt` | Email result filename |
| `extractedPhoneNumbersFile` | `phones.txt` | Phone result filename |
| `stopwordsFile` | `src/main/java/ir/barasm/stopwords-all.json` | Stopword JSON file |
| `trainDataDirectory` | `D:/ClassifierTrainData` | Directory containing category training URL files |

Update these values before running the application. The class has no command-
line argument parser or external configuration file.

### Crawl Storage

The default storage location is:

```text
D:/CrawlFolder/
```

Create the directory and place `seeds.txt` inside it:

```text
D:/CrawlFolder/seeds.txt
```

Example `seeds.txt`:

```text
https://example.com/
https://example.org/
```

For a Unix-like system, update `crawlStorageFolder` to a valid local path, for
example:

```java
public static String crawlStorageFolder = "/var/tmp/email-crawler/";
public static String seedsFile = "seeds.txt";
```

Make sure the final result paths are writable. The application appends results
to:

- `<crawlStorageFolder>/emails.txt`
- `<crawlStorageFolder>/phones.txt`

## Page Classification Training

The classifier reads training URL lists from `trainDataDirectory`. The directory
is expected to contain category files, with one URL per line:

```text
D:/ClassifierTrainData/
├── business.txt
├── education.txt
├── technology.txt
└── ...
```

The filename (without any transformation) is used as the category name. For
example, `business.txt` is used as the `business.txt` category label.

The implementation loads category files and obtains page text with jsoup. Each
category file should contain reachable HTML pages. The application currently
expects **at least 15 category files** because `PageClassifier.init()` loops
from `0` to `14`.

## Running

The entry point is
[`ir.barasm.view.Program`](src/main/java/ir/barasm/view/Program.java).

From IntelliJ IDEA or Eclipse, run `Program.main(String[] args)`.

From a command line, compile and build a runtime classpath with Maven:

```bash
mvn compile
mvn dependency:build-classpath -Dmdep.outputFile=classpath.txt
java -cp "target/classes:$(cat classpath.txt)" ir.barasm.view.Program
```

On Windows PowerShell, use:

```powershell
mvn compile
mvn dependency:build-classpath -Dmdep.outputFile=classpath.txt
$classpath = Get-Content -Raw classpath.txt
java -cp "target\classes;$classpath" ir.barasm.view.Program
```

Create `D:/CrawlFolder/seeds.txt` and configure the crawl and training paths
before starting. With the default configuration, crawler output and extracted
results are written beneath `D:/CrawlFolder/`.

The application prints each visited URL and each predicted page category to
standard output.

## Output Formats

### Emails

The email extractor writes one match per line to `emails.txt`. It recognizes
addresses such as:

```text
person@example.com
person[at]example.com
```

The `[at]` text is written as found and is not converted to `@`. The extractor
does not currently deduplicate addresses.

### Phone Numbers

The phone extractor writes regex matches to `phones.txt`. It supports optional
international prefixes, parentheses, and common separators, including forms
like:

```text
+1 (555) 123-4567
001-555-123-4567
```

Phone format recognition is based on regular expressions and may produce
false positives or miss unlisted formats.

## Project Structure

```text
src/main/java/ir/barasm/
├── Helper.java                         # File and text utility methods
├── Stemmer.java                        # Porter stemmer implementation
├── Variables.java                      # Runtime configuration
├── stopwords-all.json                  # Stopword lists
├── model/
│   └── Queue.java                      # Shared crawled-page queue
├── presenter/
│   ├── IService.java                   # Service execution contract
│   ├── concurrent/
│   │   ├── Agent.java                  # Thread wrapper
│   │   └── Mutex.java                  # Processor synchronization
│   ├── grabber/
│   │   ├── Grabber.java                # crawler4j controller setup
│   │   ├── GrabberAgent.java           # Grabber thread wrapper
│   │   └── PageCrawler.java            # Page visit and queueing logic
│   ├── process/
│   │   ├── Processor.java              # Processing coordinator
│   │   ├── ProcessorAgent.java          # Processor thread wrapper
│   │   ├── PageClassifier.java          # Naive Bayes page classification
│   │   ├── EmailExtractor.java          # Email regex extraction
│   │   ├── PhoneNumberExtractor.java    # Phone regex extraction
│   │   └── IProcessorEvent.java         # Queue-ready notification
│   └── queue/
│       └── QueueManager.java            # Queue access wrapper
└── view/
    └── Program.java                     # Application entry point
```

## Dependencies

| Dependency | Purpose |
| --- | --- |
| `crawler4j 4.4.0` | Web crawling and `robots.txt` handling |
| `Java-Naive-Bayes-Classifier 1.0.7` | Page classification |
| `org.json 20180130` | Stopword JSON loading |
| `jsoup 1.11.3` | HTML retrieval and parsing |

## Known Limitations

- Configuration is hard-coded in `Variables.java`; there are no CLI flags or
  environment variables.
- Seed and output paths use the crawl storage folder, and the defaults are
  Windows-specific.
- `Queue.addText` currently adds text to the HTML list, so the text queue is not
  populated through that method.
- `Queue.emptyQueue` clears HTML but does not clear text entries.
- Page classification currently hard-codes a 15-file training loop.
- Category order and category names depend on directory listing behavior.
- Stopword removal reads the stopword file as a single JSON line.
- Extracted emails and phone numbers are appended without deduplication.
- Regex extraction can miss valid formats and may match invalid text.
- The processor runs indefinitely; it does not expose a clean stop or shutdown
  command.
- Exceptions are printed to the console rather than routed through structured
  logging or metrics.
- No automated test suite or license file is currently included.

## Responsible Crawling

Only crawl websites that you are authorized to access. The crawler honors
`robots.txt`, but you should also:

- Check the target site's terms of service
- Use a low page limit and depth while testing
- Avoid collecting personal data unless required and lawful
- Secure extracted email and phone data
- Remove or anonymize collected data when it is no longer needed

## Development

Run the Maven test lifecycle:

```bash
mvn test
```

The repository does not currently contain tests under `src/test`. `mvn test`
will compile the project and report no test classes if the build succeeds.

## License

No license file is currently included in this repository. No license rights
should be assumed until the project owner adds an explicit license.
