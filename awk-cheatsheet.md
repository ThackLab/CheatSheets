# AWK CHEATSHEET - EXPLAINED

## WHAT IS AWK?
AWK reads files line by line, splits each line into fields (columns), and lets you process them.

Think: Excel formulas, but for text files in the command line.

## BASIC SYNTAX
```bash
awk 'pattern { action }' file
```

**Breaking it down:**
- `pattern` = Which lines to process (if omitted, processes ALL lines)
- `action` = What to do with those lines (if omitted, prints the line)
- `file` = The file to read (if omitted, reads from stdin)

**Examples:**
```bash
awk '{ print }' file                       # Print every line (same as 'cat file')
awk '/error/' file                         # Print lines containing "error"
awk '/error/ { print $1 }' file            # Print first field of lines with "error"
awk -F':' '{ print $1 }' file              # Use colon as separator, print first field
awk -v name="John" '{ print name }' file   # Pass a variable into awk
awk -f script.awk file                     # Read awk commands from a file
```

## STRUCTURE - THREE BLOCKS
```bash
BEGIN { }     # Runs ONCE before reading any lines (setup)
{ }           # Runs for EACH line in the file (main processing)
END { }       # Runs ONCE after all lines processed (summary)
```

**Example - Count lines:**
```bash
awk 'BEGIN { count=0 } { count++ } END { print "Total:", count }' file
```
- `BEGIN`: Initialize count to 0
- Main block: For each line, add 1 to count
- `END`: Print final count

## PATTERNS - WHICH LINES TO PROCESS

Patterns tell AWK which lines to run the action on. No pattern = ALL lines.

```bash
/error/              # Lines containing "error" anywhere
/^error/             # Lines STARTING with "error"
/error$/             # Lines ENDING with "error"
$1 == "root"         # Lines where first field equals "root"
$1 ~ /error/         # Lines where first field contains "error"
$1 !~ /error/        # Lines where first field does NOT contain "error"
NR == 5              # Only line number 5
NR > 5 && NR < 10    # Lines 6 through 9 (AND operator)
NR == 1 || NR == 5   # Line 1 OR line 5 (OR operator)
$3 > 100             # Lines where 3rd field is greater than 100
!$1                  # Lines where first field is empty or zero
NF > 5               # Lines with more than 5 fields
length($0) > 80      # Lines longer than 80 characters
```

**Multiple patterns:**
```bash
awk '/start/,/end/' file    # All lines between "start" and "end" (inclusive)
```

## BUILT-IN VARIABLES - THE CRITICAL ONES

### FIELDS (Columns)
```
$0          # The ENTIRE current line (all fields together)
$1          # First field (column 1)
$2          # Second field (column 2)
$3          # Third field (column 3)
$n          # nth field
$NF         # LAST field (NF = number of fields)
$(NF-1)     # Second-to-last field
```

**Example with line: "John Doe 25 NYC"**
```
$0 = "John Doe 25 NYC"
$1 = "John"
$2 = "Doe"
$3 = "25"
$4 = "NYC"
NF = 4
$NF = "NYC" (last field)
$(NF-1) = "25" (second-to-last)
```

### LINE TRACKING
```
NR          # Number of Records (current line number across ALL files)
FNR         # File Number of Records (line number in CURRENT file only)
```

**Example processing 2 files with 3 lines each:**
```
File1 line 1: NR=1, FNR=1
File1 line 2: NR=2, FNR=2
File1 line 3: NR=3, FNR=3
File2 line 1: NR=4, FNR=1  ← FNR resets, NR continues
File2 line 2: NR=5, FNR=2
File2 line 3: NR=6, FNR=3
```

### FIELD COUNTING
```
NF          # Number of Fields (how many columns in current line)
```

**Example:**
```bash
# File content: "a b c"
awk '{ print NF }' file        # Prints: 3
awk '{ print $NF }' file       # Prints: c (last field)
awk 'NF > 2' file              # Only print lines with more than 2 fields
```

### SEPARATORS
```
FS          # Field Separator (what splits columns) - DEFAULT: space/tab
OFS         # Output Field Separator (what prints between columns) - DEFAULT: space
RS          # Record Separator (what splits lines) - DEFAULT: newline
ORS         # Output Record Separator (what prints between lines) - DEFAULT: newline
```

**Example - Change separators:**
```bash
# File with colons: "name:age:city"
awk -F':' '{ print $1, $2 }' file          # Input separator = colon
# Prints: name age

awk -F':' 'BEGIN {OFS=","} { print $1, $2 }' file    # Output separator = comma
# Prints: name,age

awk 'BEGIN {FS=":"; OFS="\t"} { print $1, $2 }' file  # Input=colon, Output=tab
# Prints: name    age
```

### FILE INFORMATION
```
FILENAME    # Name of the current file being processed
ARGC        # Number of command line arguments (includes awk itself)
ARGV        # Array of command line arguments
```

**Example:**
```bash
awk '{ print FILENAME, NR, $0 }' file1.txt file2.txt
# Prints filename, line number, and content for each line
```

## FIELD SEPARATORS - HOW AWK SPLITS COLUMNS

By default, AWK splits on whitespace (spaces/tabs). You can change this.

```bash
# Colon separator (common for /etc/passwd)
awk -F':' '{ print $1 }' /etc/passwd

# Comma separator (CSV files)
awk -F',' '{ print $1, $3 }' data.csv

# Tab separator
awk -F'\t' '{ print $1 }' file

# Multiple separators (colon OR comma)
awk -F'[,:]' '{ print $1 }' file

# Set in BEGIN block (same as -F)
awk 'BEGIN {FS=":"} { print $1 }' file

# Change OUTPUT separator
awk 'BEGIN {OFS="|"} { print $1, $2, $3 }' file    # Prints: field1|field2|field3
```

**Common separator patterns:**
```bash
-F':'      # /etc/passwd, /etc/group files
-F','      # CSV files
-F'\t'     # TSV (tab-separated) files
-F'[,;]'   # Comma OR semicolon
-F' +'     # Multiple spaces (regex)
```

## OPERATORS - WHAT YOU CAN DO WITH DATA

### Arithmetic (Math)
```
+       # Add:              5 + 3 = 8
-       # Subtract:         5 - 3 = 2
*       # Multiply:         5 * 3 = 15
/       # Divide:           6 / 2 = 3
%       # Modulo (remainder): 5 % 2 = 1
^       # Power:            2 ^ 3 = 8
**      # Power (same):     2 ** 3 = 8
++      # Increment:        x++ (add 1 AFTER using x), ++x (add 1 BEFORE)
--      # Decrement:        x-- (subtract 1 AFTER), --x (subtract 1 BEFORE)
```

**Examples:**
```bash
awk '{ print $1 + $2 }' file           # Add first two fields
awk '{ print $1 * 2 }' file            # Double first field
awk '{ sum += $1 }' file               # Add $1 to sum (same as: sum = sum + $1)
awk '{ count++ }' file                 # Increment count by 1
```

### Comparison (Testing)
```
==      # Equal to:           $1 == "root"
!=      # Not equal to:       $1 != "root"
<       # Less than:          $3 < 100
>       # Greater than:       $3 > 100
<=      # Less or equal:      $3 <= 100
>=      # Greater or equal:   $3 >= 100
```

**Examples:**
```bash
awk '$3 > 100' file                    # Lines where field 3 > 100
awk '$1 == "root"' file                # Lines where field 1 equals "root"
awk '$2 != "" ' file                   # Lines where field 2 is not empty
```

### Logical (Combining Conditions)
```
&&      # AND (both must be true):    $1 == "root" && $3 > 100
||      # OR (either can be true):    $1 == "root" || $3 > 100
!       # NOT (reverses condition):   !($3 > 100)  means  $3 <= 100
```

**Examples:**
```bash
awk '$1 == "root" && $3 > 100' file    # Field 1 is root AND field 3 > 100
awk '$1 == "root" || $1 == "admin"' file    # Field 1 is root OR admin
awk '!($3 < 100)' file                 # NOT less than 100 (same as >= 100)
```

### String Matching
```
~       # Matches regex:        $1 ~ /^[aA]/    (starts with a or A)
!~      # Doesn't match regex:  $1 !~ /^[aA]/   (doesn't start with a or A)
```

**Examples:**
```bash
awk '$1 ~ /error/' file                # Field 1 contains "error"
awk '$1 ~ /^error/' file               # Field 1 STARTS with "error"
awk '$1 !~ /error/' file               # Field 1 does NOT contain "error"
```

### Assignment (Storing Values)
```
=       # Assign:           x = 5
+=      # Add and assign:   x += 3   (same as: x = x + 3)
-=      # Subtract:         x -= 3   (same as: x = x - 3)
*=      # Multiply:         x *= 3   (same as: x = x * 3)
/=      # Divide:           x /= 3   (same as: x = x / 3)
%=      # Modulo:           x %= 3   (same as: x = x % 3)
^=      # Power:            x ^= 3   (same as: x = x ^ 3)
```

**Examples:**
```bash
awk '{ sum += $1 }' file               # Add $1 to sum
awk '{ count++ }' file                 # Increment count
awk '{ total = $2 + $3; print total }' file    # Create variable, use it
```

### Ternary (Inline If/Else)
```
condition ? true_value : false_value
```

**Examples:**
```bash
awk '{ print ($3 > 100) ? "high" : "low" }' file
awk '{ result = ($1 == "root") ? "admin" : "user"; print result }' file
```

## CONTROL STRUCTURES - CONTROLLING FLOW

### If/Else - Make Decisions
```bash
# Simple if
{ if ($3 > 100) print "high" }

# If/else
{ if ($3 > 100) print "high"; else print "low" }

# If/else if/else
{ 
  if ($3 > 100) 
    print "high"
  else if ($3 > 50) 
    print "medium"
  else 
    print "low"
}

# Skip to next line
{ if ($1 == "root") next; print $0 }    # Skip lines where $1 is "root"
```

### For Loop - Repeat N Times
```bash
# Loop through numbers 1 to NF (all fields)
{ for (i=1; i<=NF; i++) print $i }

# Loop with custom range
{ for (i=1; i<=3; i++) print "Line", i }

# Loop through array
for (key in array) print key, array[key]
```

**Examples:**
```bash
# Print all fields, one per line
awk '{ for (i=1; i<=NF; i++) print $i }' file

# Print fields in reverse order
awk '{ for (i=NF; i>=1; i--) printf "%s ", $i; print "" }' file

# Sum all fields in a line
awk '{ sum=0; for (i=1; i<=NF; i++) sum+=$i; print sum }' file
```

### While Loop - Repeat While Condition True
```bash
# Basic while loop
{ i=1; while (i<=3) { print $i; i++ } }

# Process until condition
{ i=1; while (i<=NF && $i != "stop") { print $i; i++ } }
```

### Do-While Loop - Execute At Least Once
```bash
{ i=1; do { print $i; i++ } while (i<=3) }
```

### Flow Control Keywords
```
next        # Skip to next line immediately (stop processing current line)
exit        # Exit AWK immediately (but still runs END block)
exit 1      # Exit with error code 1
```

**Examples:**
```bash
# Skip blank lines
awk 'NF == 0 { next } { print }' file

# Stop processing after finding match
awk '/STOP/ { exit } { print }' file

# Skip header line
awk 'NR == 1 { next } { print }' file
```

## ARRAYS - STORING MULTIPLE VALUES

AWK arrays are **associative** (like hash maps/dictionaries). Use any string or number as a key.

### Basic Array Usage
```bash
# Create/assign
array[key] = value
array["name"] = "John"
array[1] = "first"
count[word]++              # Increment count for this word

# Access
print array["name"]        # Prints: John
print array[1]             # Prints: first

# Check if key exists
if ("name" in array) print "exists"
if (!(key in array)) print "doesn't exist"

# Delete element
delete array[key]

# Delete entire array
delete array
```

### Common Array Patterns

**Count word frequency:**
```bash
awk '{ for(i=1; i<=NF; i++) count[$i]++ } END { for(w in count) print w, count[w] }' file
```
- For each field, increment its count
- At end, print all words and their counts

**Sum by category:**
```bash
awk '{ sum[$1] += $2 } END { for(key in sum) print key, sum[key] }' file
```
- First field is the key, second field is value to sum
- Example: "apple 5" and "apple 3" → apple gets summed to 8

**Track unique values:**
```bash
awk '{ seen[$1] = 1 } END { for(val in seen) print val }' file
```
- Store each unique value as a key
- Print all unique keys at the end

### Multi-Dimensional Arrays (Fake)

AWK doesn't have true multi-dimensional arrays, but you can fake it:

```bash
# Create "2D" array using comma
array[row,col] = value
array[1,1] = "A1"
array[1,2] = "A2"
array[2,1] = "B1"

# Access
print array[1,2]           # Prints: A2

# Loop through
for (key in array) print key, array[key]
# Prints: 1,1 A1   1,2 A2   2,1 B1
```

**How it works:** AWK concatenates "1,1" into a single string key "1\0341" (using SUBSEP)

### Loop Through Arrays
```bash
# Basic loop
for (key in array) {
    print key, array[key]
}

# Count items in array
count = 0
for (key in array) count++
print "Array has", count, "items"

# Or use length() function
print "Array has", length(array), "items"
```

**IMPORTANT:** Array iteration order is **NOT guaranteed**. Don't rely on any specific order.

## BUILT-IN FUNCTIONS

### String Functions

**length(str)** - Get length of string
```bash
length("hello")                # Returns: 5
length($0)                     # Length of current line
length($1)                     # Length of first field
awk 'length > 80' file         # Lines longer than 80 characters
```

**substr(str, start, len)** - Extract substring (1-indexed!)
```bash
substr("hello", 2, 3)          # Returns: "ell" (starts at position 2, takes 3 chars)
substr("hello", 2)             # Returns: "ello" (from position 2 to end)
awk '{ print substr($0, 1, 5) }' file    # First 5 characters of each line
```

**index(str, search)** - Find position of substring
```bash
index("hello", "ll")           # Returns: 3 (position where "ll" starts)
index("hello", "x")            # Returns: 0 (not found)
awk '{ pos = index($0, "error"); if (pos > 0) print "Found at", pos }' file
```

**split(str, array, sep)** - Split string into array
```bash
split("a:b:c", arr, ":")       # arr[1]="a", arr[2]="b", arr[3]="c"
                               # Returns: 3 (number of elements)
awk '{ n = split($0, words, " "); for(i=1; i<=n; i++) print words[i] }' file
```

**sub(regex, replacement, target)** - Replace FIRST match
```bash
sub(/old/, "new", $0)          # Replace first "old" with "new" in $0
sub(/old/, "new")              # If target omitted, uses $0
awk '{ sub(/error/, "ERROR"); print }' file    # Capitalize first "error"
```

**gsub(regex, replacement, target)** - Replace ALL matches (global)
```bash
gsub(/old/, "new", $0)         # Replace ALL "old" with "new"
gsub(/ /, "_")                 # Replace all spaces with underscores
awk '{ gsub(/[0-9]/, "X"); print }' file    # Replace all digits with X
```

**match(str, regex)** - Test if regex matches (sets RSTART and RLENGTH)
```bash
match("hello123", /[0-9]+/)    # Returns: 6 (position where match starts)
                               # RSTART = 6, RLENGTH = 3
if (match($0, /error/)) print "Found error at position", RSTART
```

**tolower(str)** - Convert to lowercase
```bash
tolower("HELLO")               # Returns: "hello"
awk '{ print tolower($0) }' file    # Convert entire file to lowercase
```

**toupper(str)** - Convert to uppercase
```bash
toupper("hello")               # Returns: "HELLO"
awk '{ $1 = toupper($1); print }' file    # Capitalize first field only
```

**sprintf(format, ...)** - Formatted string (doesn't print, returns string)
```bash
sprintf("%s-%03d", "ID", 5)    # Returns: "ID-005"
name = sprintf("file_%d.txt", NR)    # Create filename
awk '{ msg = sprintf("Error on line %d", NR); print msg }' file
```

### Math Functions

**int(x)** - Get integer part (truncates, doesn't round)
```bash
int(3.7)                       # Returns: 3
int(-3.7)                      # Returns: -3
awk '{ print int($1) }' file   # Remove decimals from first field
```

**sqrt(x)** - Square root
```bash
sqrt(16)                       # Returns: 4
sqrt(2)                        # Returns: 1.41421...
```

**exp(x)** - Exponential (e^x)
```bash
exp(1)                         # Returns: 2.71828... (Euler's number)
exp(2)                         # Returns: 7.38906...
```

**log(x)** - Natural logarithm (base e)
```bash
log(2.71828)                   # Returns: 1 (approximately)
log(10)                        # Returns: 2.30259...
```

**sin(x)**, **cos(x)**, **atan2(y,x)** - Trigonometric functions (radians)
```bash
sin(0)                         # Returns: 0
cos(0)                         # Returns: 1
atan2(1, 1)                    # Returns: 0.785398... (45 degrees in radians)
```

**rand()** - Random number between 0 and 1 (exclusive)
```bash
rand()                         # Returns: 0.234523... (random)
int(rand() * 100)              # Random integer 0-99
int(rand() * 10) + 1           # Random integer 1-10
```

**srand(seed)** - Seed random number generator
```bash
srand()                        # Seed with current time (different each run)
srand(42)                      # Seed with specific value (same sequence each time)
awk 'BEGIN { srand(); print rand() }' file    # Random number
```

### I/O Functions

**print** - Print with spaces between arguments
```bash
print "hello"                  # Prints: hello
print $1, $2                   # Prints: field1 field2 (with OFS between)
print $1 $2                    # Prints: field1field2 (concatenated, no space)
```

**printf(format, ...)** - Formatted print (no automatic newline)
```bash
printf "Name: %s\n", $1        # Format with newline
printf "%-10s %5d\n", $1, $2   # Left-align string, right-align number
```

**getline** - Read next line (returns 1=success, 0=EOF, -1=error)
```bash
getline                        # Read next line into $0
getline var                    # Read next line into variable
getline < "file.txt"           # Read from specific file
"command" | getline            # Read from command output
```

**system(command)** - Execute shell command (returns exit code)
```bash
system("ls -l")                # Run command, output goes to screen
system("mkdir /tmp/test")      # Create directory
ret = system("grep pattern file")    # Capture exit code
```

**close(file_or_command)** - Close file or pipe
```bash
close("file.txt")              # Close file
close("command")               # Close pipe
```

**IMPORTANT:** Always close files/pipes when using getline or print redirection in loops!

## COMMON OPTIONS
```
-F sep          # Field separator
-v var=val      # Set variable before BEGIN
-f file         # Read program from file
-c              # Compatibility mode (standard awk)
--posix         # POSIX mode (no extensions)
-k              # Enable CSV mode
```

## PRINTF FORMAT SPECIFIERS - FORMATTED OUTPUT

Printf lets you control exactly how output looks (unlike print which just adds spaces).

### Format Specifiers
```
%s      # String
%d      # Decimal integer (whole number)
%f      # Floating point (decimal number)
%e      # Scientific notation (1.23e+02)
%g      # Shortest of %f or %e
%c      # Single character
%x      # Hexadecimal (base 16)
%o      # Octal (base 8)
%%      # Literal % symbol
```

### Width and Alignment
```
%10s     # Right-align in 10 characters:  "     hello"
%-10s    # Left-align in 10 characters:   "hello     "
%010d    # Pad with zeros:                "0000000042"
%.2f     # 2 decimal places:              "3.14"
%10.2f   # 10 chars wide, 2 decimals:     "      3.14"
```

### Examples
```bash
# Basic formatting
printf "%s\n", "hello"                      # hello

# Multiple values
printf "%s is %d years old\n", "John", 25   # John is 25 years old

# Number formatting
printf "%d\n", 42                           # 42
printf "%5d\n", 42                          # "   42" (right-aligned in 5 spaces)
printf "%05d\n", 42                         # "00042" (zero-padded)
printf "%.2f\n", 3.14159                    # 3.14 (2 decimal places)

# Column alignment
printf "%-10s %5d\n", "John", 25            # "John          25"
printf "%-10s %5d\n", "Alice", 30           # "Alice         30"

# Practical table
awk '{ printf "%-15s %8.2f %5d%%\n", $1, $2, $3 }' file
# Field 1: 15 chars left-aligned
# Field 2: 8 chars with 2 decimals
# Field 3: 5 chars with % symbol
```

**Remember:** Printf does NOT add newline automatically! Add `\n` yourself.

## REGEX PATTERNS - MATCHING TEXT

Regular expressions let you match patterns in text.

### Basic Regex Symbols
```
.       # Any single character
^       # Start of line
$       # End of line
*       # 0 or more of previous character
+       # 1 or more of previous character
?       # 0 or 1 of previous character
[]      # Character class (any one of these)
[^]     # Negated class (NOT any of these)
|       # OR (alternation)
()      # Grouping
\       # Escape special character
```

### Practical Examples
```bash
/error/              # Contains "error" anywhere
/^error/             # Starts with "error"
/error$/             # Ends with "error"
/^error$/            # Entire line is exactly "error"

/[aeiou]/            # Contains any vowel
/^[A-Z]/             # Starts with uppercase letter
/[0-9]/              # Contains a digit
/[0-9]+/             # Contains one or more digits

/^[^#]/              # Doesn't start with # (NOT symbol: ^)
/[^0-9]/             # Contains non-digit character

/cat|dog/            # Contains "cat" OR "dog"
/^(cat|dog)/         # Starts with "cat" OR "dog"

/error.*/            # "error" followed by anything
/^.{5}$/             # Exactly 5 characters
/[0-9]{3}/           # Exactly 3 digits
/[0-9]{2,4}/         # 2 to 4 digits

/\./                 # Literal dot (escaped)
/\*/                 # Literal asterisk
/\$/                 # Literal dollar sign
```

### Using Regex in AWK
```bash
# Match lines
awk '/^error/' file                     # Lines starting with "error"
awk '/[0-9]+/' file                     # Lines containing numbers

# Match fields
awk '$1 ~ /^[A-Z]/' file                # Field 1 starts with uppercase
awk '$2 !~ /[0-9]/' file                # Field 2 has no digits

# Extract with match()
awk 'match($0, /[0-9]+/) { print substr($0, RSTART, RLENGTH) }' file

# Replace with sub/gsub
awk '{ gsub(/[0-9]/, "X"); print }' file    # Replace all digits with X
```

## PRACTICAL EXAMPLES

### Basic Operations
```bash
# Print specific columns
awk '{ print $1, $3 }' file

# Print last column
awk '{ print $NF }' file

# Print second-to-last column
awk '{ print $(NF-1) }' file

# Sum column
awk '{ sum += $1 } END { print sum }' file

# Average of column
awk '{ sum += $1; count++ } END { print sum/count }' file

# Count lines
awk 'END { print NR }' file

# Count non-empty lines
awk 'NF > 0 { count++ } END { print count }' file
```

### Filtering
```bash
# Lines matching pattern
awk '/pattern/' file

# Lines NOT matching
awk '!/pattern/' file

# Lines where field matches
awk '$3 ~ /pattern/' file

# Lines between patterns (inclusive)
awk '/start/,/end/' file

# Print line numbers with matches
awk '/pattern/ { print NR, $0 }' file

# Lines longer than 80 chars
awk 'length > 80' file

# Empty lines
awk 'NF == 0' file

# Non-empty lines
awk 'NF > 0' file
```

### Field Manipulation
```bash
# Swap columns
awk '{ print $2, $1 }' file

# Add column
awk '{ print $0, $1+$2 }' file

# Modify field
awk '{ $2 = $2 * 2; print }' file

# Remove field (shift left)
awk '{ $2=""; print }' file  # Leaves space
awk '{ for(i=1;i<=NF;i++) if(i!=2) printf "%s ", $i; print "" }' file

# Print fields in reverse
awk '{ for(i=NF; i>0; i--) printf "%s ", $i; print "" }' file
```

### Data Processing
```bash
# Remove duplicates (keep first occurrence)
awk '!seen[$0]++' file

# Count word frequency
awk '{ for(i=1;i<=NF;i++) count[$i]++ } END { for(w in count) print w, count[w] }' file

# Sum by group (first column is key)
awk '{ sum[$1] += $2 } END { for(key in sum) print key, sum[key] }' file

# Find min/max
awk 'NR==1 { max=$1; min=$1 } { if($1>max) max=$1; if($1<min) min=$1 } END { print "Min:", min, "Max:", max }' file

# Running total
awk '{ sum += $1; print $0, sum }' file
```

### CSV Processing
```bash
# CSV with commas (quoted fields)
awk -F',' '{ gsub(/"/, "", $2); print $2 }' file

# CSV mode (handles quotes properly)
awk -k '{ print $2 }' file.csv

# Convert CSV to TSV
awk -k 'BEGIN { OFS="\t" } { $1=$1; print }' file.csv
```

### Text Transformation
```bash
# Convert to lowercase
awk '{ print tolower($0) }' file

# Convert to uppercase
awk '{ print toupper($0) }' file

# Replace text
awk '{ gsub(/old/, "new"); print }' file

# Remove leading/trailing whitespace
awk '{ gsub(/^[ \t]+|[ \t]+$/, ""); print }' file

# Add line numbers
awk '{ print NR, $0 }' file

# Add prefix to each line
awk '{ print "PREFIX:", $0 }' file
```

### Multi-File Processing
```bash
# Process multiple files, track filename
awk '{ print FILENAME, NR, FNR, $0 }' file1 file2

# Different action per file
awk 'FNR==1 { print "--- File:", FILENAME } { print }' file1 file2

# Join files (match first column)
awk 'NR==FNR { a[$1]=$2; next } $1 in a { print $0, a[$1] }' file1 file2
```

### Advanced Patterns
```bash
# Process only lines 10-20
awk 'NR>=10 && NR<=20' file

# Skip first N lines
awk 'NR>5' file

# Every Nth line
awk 'NR%5==0' file

# Lines with specific number of fields
awk 'NF==3' file

# Print paragraph (blank line separated)
awk 'BEGIN { RS="" } { print NR, $0 }' file
```

### Combining Conditions
```bash
# Multiple conditions (AND)
awk '$1=="root" && $3>100' file

# Multiple conditions (OR)
awk '$1=="root" || $3>100' file

# Complex conditions
awk '$1~/^[aA]/ && $3>100 || NR==1' file

# Negation
awk '!($3<100)' file
```

### Output Formatting
```bash
# Fixed width columns
awk '{ printf "%-10s %-10s\n", $1, $2 }' file

# Aligned numbers
awk '{ printf "%5d %8.2f\n", $1, $2 }' file

# Custom separator
awk 'BEGIN { OFS=" | " } { print $1, $2, $3 }' file

# Pretty table
awk 'BEGIN { print "Name\tAge\tCity" } { print $1"\t"$2"\t"$3 }' file
```

### System Integration
```bash
# Execute command for each line
awk '{ system("echo Processing: " $1) }' file

# Read command output
awk 'BEGIN { "date" | getline d; print "Today is", d }'

# Write to multiple files
awk '{ print > $1".txt" }' file

# Append to file
awk '{ print >> "output.txt" }' file
```

### Log Analysis
```bash
# Count status codes (access logs)
awk '{ count[$9]++ } END { for(code in count) print code, count[code] }' access.log

# Sum bytes transferred
awk '{ sum += $10 } END { print "Total:", sum }' access.log

# Top 10 IPs
awk '{ count[$1]++ } END { for(ip in count) print count[ip], ip }' access.log | sort -rn | head -10

# Filter by time range
awk -F'[: ]' '$2>=10 && $2<=12' access.log

# Unique visitors
awk '{ ips[$1]=1 } END { print "Unique IPs:", length(ips) }' access.log
```

### Data Validation
```bash
# Find lines with wrong field count
awk 'NF != 5 { print "Line", NR, "has", NF, "fields" }' file

# Check for numeric fields
awk '$3 !~ /^[0-9]+$/ { print "Line", NR, ": non-numeric value in field 3" }' file

# Find duplicate keys
awk '{ if($1 in seen) print "Duplicate:", $1; seen[$1]=1 }' file

# Validate email format
awk '$0 !~ /@.*\./ { print "Invalid email:", $0 }' emails.txt
```

### Complex Examples
```bash
# Calculate moving average (3 lines)
awk '{ val[NR]=$1 } END { for(i=2; i<NR; i++) print (val[i-1]+val[i]+val[i+1])/3 }' file

# Transpose rows/columns
awk '{ for(i=1; i<=NF; i++) a[i,NR]=$i; nf=NF } END { for(i=1; i<=nf; i++) { for(j=1; j<=NR; j++) printf "%s ", a[i,j]; print "" } }' file

# Generate histogram
awk '{ count[int($1/10)*10]++ } END { for(bin in count) print bin, count[bin] }' file

# Find mode (most common value)
awk '{ count[$1]++ } END { max=0; for(v in count) if(count[v]>max) {max=count[v]; mode=v} print mode }' file

# Merge lines (join every N lines)
awk 'ORS=NR%3?",":"\n"' file
```

## COMMON PATTERNS

### Deduplication
```bash
awk '!seen[$0]++' file                    # Remove duplicate lines
awk '!seen[$1]++' file                    # Remove based on first field
awk '!seen[$1,$2]++' file                 # Remove based on multiple fields
```

### Aggregation
```bash
awk '{ sum[$1] += $2; count[$1]++ } END { for(k in sum) print k, sum[k]/count[k] }' file
```

### Filtering with State
```bash
awk '/START/ { flag=1; next } /END/ { flag=0 } flag' file   # Between markers
```

### Columnar Math
```bash
awk '{ for(i=1; i<=NF; i++) sum[i]+=$i } END { for(i=1; i<=NF; i++) print sum[i] }' file
```

## IMPORTANT TIPS

1. **Always quote your awk program** - Use single quotes to prevent shell interpretation
   ```bash
   awk '{ print $1 }' file     # Good
   awk { print $1 } file       # Bad - shell interprets the braces
   ```

2. **Fields are 1-indexed** - $1 is first field, NOT $0
   ```bash
   $0 = entire line
   $1 = first field
   $2 = second field
   ```

3. **$1=$1 forces line re-evaluation** - Useful to apply new FS or OFS
   ```bash
   awk 'BEGIN {OFS=","} { $1=$1; print }' file    # Convert spaces to commas
   ```

4. **Arrays are associative** - Keys can be strings, not just numbers
   ```bash
   count["apple"]++        # "apple" is the key
   count[5]++              # 5 is the key
   ```

5. **Default action is print** - These are equivalent:
   ```bash
   awk '1' file            # Prints all lines
   awk '{ print }' file    # Same thing
   awk '{ print $0 }' file # Same thing
   ```

6. **Empty pattern matches all** - These are equivalent:
   ```bash
   awk '{ print $1 }' file        # Process all lines
   awk '1 { print $1 }' file      # Same (1 is always true)
   ```

7. **Use BEGIN for setup** - Set variables before processing any lines
   ```bash
   awk 'BEGIN { FS=":"; OFS="\t" } { print $1, $2 }' file
   ```

8. **NF recalculates when you modify fields**
   ```bash
   awk '{ $2 = ""; print NF }' file    # NF updates after changing $2
   ```

9. **Uninitialized variables default to 0 or ""** depending on context
   ```bash
   awk '{ sum += $1 } END { print sum }' file    # sum starts at 0
   ```

10. **FILENAME is empty when reading stdin**
    ```bash
    cat file | awk '{ print FILENAME }'    # Prints nothing
    awk '{ print FILENAME }' file          # Prints: file
    ```

## COMMON MISTAKES (GOTCHAS)

1. **Using = instead of ==** for comparison
   ```bash
   awk '$1 = "root"' file      # WRONG - assigns "root" to $1
   awk '$1 == "root"' file     # CORRECT - tests if $1 equals "root"
   ```

2. **String vs numeric comparison**
   ```bash
   "10" < "9"     # TRUE (string comparison: "1" comes before "9")
   10 < 9         # FALSE (numeric comparison)
   ```

3. **Forgetting newline in printf**
   ```bash
   printf "hello"              # No newline - output continues on same line
   printf "hello\n"            # Correct - adds newline
   ```

4. **Regex needs slashes**
   ```bash
   awk '$1 ~ "error"' file     # WRONG - treats as string
   awk '$1 ~ /error/' file     # CORRECT - treats as regex
   ```

5. **Modifying $0 recalculates all fields**
   ```bash
   awk '{ $0 = toupper($0); print $1 }' file    # All fields recalculated
   ```

6. **getline returns values you should check**
   ```bash
   getline            # Returns: 1 (success), 0 (EOF), -1 (error)
   
   # Good practice:
   if ((getline line) > 0) { print line }
   ```

7. **Not closing files in loops causes "too many open files"**
   ```bash
   # Bad:
   awk '{ print > $1".txt" }' file    # Opens many files
   
   # Good:
   awk '{ print > $1".txt"; close($1".txt") }' file
   ```

8. **Array iteration order is random** - Don't rely on any specific order
   ```bash
   for (key in array) print key    # Order is NOT guaranteed
   ```

9. **Forgetting to initialize in BEGIN**
   ```bash
   # Bad:
   awk '{ sum += $1 } END { print sum/NR }'    # Works but sum not explicit
   
   # Better:
   awk 'BEGIN { sum=0; count=0 } { sum += $1; count++ } END { print sum/count }'
   ```

10. **Field modification requires print/assignment**
    ```bash
    awk '{ $1 = toupper($1) }' file          # Does nothing visible
    awk '{ $1 = toupper($1); print }' file   # Prints modified line
    ```
