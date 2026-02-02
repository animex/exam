# Codex Review - Question Clarity and Ambiguity

Notes: The items below need attention because the question or choices allow multiple interpretations, contain incorrect/invalid options, or are version-ambiguous.

- Question: "Which property defines application-specific custom tag paths?"
  Issue: Two options are the same in a case-insensitive language (`this.customTagPaths` vs `this.customtagpaths`), so there are multiple correct choices. The explanation also uses the lower-case form, adding confusion.
Y  Suggested fix: Keep only one of the two identical options, and align the explanation casing (e.g., `this.customTagPaths`).

- Question: "How do you declare a function-local variable in CFScript?"
  Issue: Option A is invalid syntax (`local myVar = value` is missing the dot), yet the correct choice says "Both A and B".
Y  Suggested fix: Change option A to `local.myVar = value` and keep "Both A and B" as correct, or remove "Both A and B" and make option B the only correct choice.

- Question: "Which scope is used to access ColdFusion built-in functionality?"
  Issue: Built-in CF functions generally require no scope, and the meaning of `cf`/`coldfusion` scope is unclear here, making the question vague.
Y  Suggested fix: Reword to a specific use-case (e.g., "Which scope exposes built-in CF services via `createObject()`?"), or remove the question.

- Question: "How do you check if a session variable exists?"
  Issue: `isDefined()` works but is discouraged; `session.hasKey()` is not a standard API (the member function is typically `keyExists()`), making the choice set confusing.
Y  Suggested fix: Replace `session.hasKey()` with `session.keyExists('varName')` and either mark both `isDefined()` and `structKeyExists()` as valid (with "Both"), or reword to "What is the recommended way..." and set `structKeyExists()` as the single correct answer. (please use the recommended way and clarify in the question: what is the best way to check if a session variable exists, include isdefined)

- Question: "What is the benefit of using cfqueryparam besides security?"
  Issue: "Smaller packet size" is not a consistent or guaranteed benefit, so "All of the above" is disputable.
Y  Suggested fix: Remove "Smaller packet size" or change the question to "Which is a common performance benefit..." and set a single correct choice.  

- Question: "What function converts a query column to an array?"
  Issue: The explanation references `queryColumnData()` but the option list contains `queryColumnToArray()` (likely invalid) and omits `queryColumnData()`.
Y  Suggested fix: Replace `queryColumnToArray()` with `queryColumnData()` ( but the correct answer is ValueArray(myQuery, "columnName"))

- Question: "How do you iterate with both index and value in a for loop?"
  Issue: Option A (`array.each()`) is not a for-loop construct; the question explicitly says "for loop".
Y  Suggested fix: Reword to "How can you iterate with both index and value?" or remove option A and add a valid for-loop-based answer.

- Question: "What operator performs case-sensitive string equality?"
  Issue: None of the options are actually correct. The explanation correctly says to use `compare()`, but that is not present in the choices.
Y Suggested fix: Change the question to "How do you perform case-sensitive string equality?" and include `compare(a,b) EQ 0` as the correct choice.

- Question: "Can cfinclude include files from parent directories?"
  Issue: The correct answer depends on sandbox/security settings, but the question assumes a single absolute answer.
Y  Suggested fix: Reword to "When sandbox security allows it, can cfinclude include parent directories?" or make "Depends on sandbox settings" the correct choice.

- Question: "How do you call a static-like method without creating an instance?"
  Issue: The answer is version-dependent. In CF2021+ you can call real static methods using `ComponentName::method()`, but the question targets pre-2021 behavior.
Y  Suggested fix: Add "(pre-CF2021)" to the question, or adjust the options/correct answer for CF2021+. (adjust the question for CF2021+)

- Question: "What cfpdf action populates PDF form fields?"
  Issue: The correct action for filling forms is typically `populate`, not `write`, so the question may be incorrect or ambiguous.
Y  Suggested fix: Verify the intended version and change the correct option to `populate`, or clarify with version-specific wording. (populate is the correct action)

- Question: "What isValid types are available?"
  Issue: The wording is grammatically unclear and can be read as multiple different questions.
Y  Suggested fix: Change to "Which isValid() types are available?" and keep the options as examples, or narrow it to one specific set.

- Question: "What function returns the type of a variable?"
  Issue: This is version-specific (CF2021+ has `typeof()`), but the question text doesn't mention the version.
Y  Suggested fix: Add "(CF2021+)" to the question text or include a pre-2021 option like `getMetadata()` and clarify the version in the prompt.

- Question: "Why is it best practice to always scope your variables?"
  Issue: Multiple options are arguably correct (clarity/intent and performance). The question implies a single best answer without stating "primary".
Y  Suggested fix: Reword to "What is the primary reason..." or change to a "select all that apply" format. (add option stating option X and Y are correct as necessary)

## Wording and Consistency Pass (Applies Across the Pool)

These are global polish items to apply consistently to all questions so they read cleanly and predictably.

- Keep tense and structure consistent: start with "What/Which/How/When/Where" and end with "?" for every question.
- Use consistent casing for tags/functions/operators: e.g., `<cfquery>`, `cfqueryparam`, `Application.cfc`, `cfif`, `eq/neq`, `AND/OR` or `and/or` (pick one style).
- When a question is version-dependent, include the version in the question text (e.g., "(CF2021+)" or "(pre-CF2021)").
- Avoid "Both/All/None/Depends" answers unless the question is explicitly a multi-select or the dependency is described in the prompt.
- Make choices parallel in grammar and specificity (e.g., all options are functions, or all are attributes, not a mix).
- For code-related options, include minimal but complete syntax (e.g., include required attributes/arguments so answers are unambiguous).

## Specific Wording/Grammar Fixes Noted

- Question: "Which CGI variable contains the query string without the leading '?'"
  Issue: Missing trailing question mark.
  Suggested fix: Add "?" at the end.

- Question: "What isValid types are available?"
  Issue: Awkward phrasing; reads like a typo.
  Suggested fix: "Which isValid() types are available?" or "Which isValid() validation types are available?"

- Question: "What does the DOES NOT CONTAIN operator do?"
  Issue: Inconsistent casing compared to other operator questions; "DOES NOT CONTAIN" looks like emphasis rather than an operator name.
  Suggested fix: Use consistent operator casing, e.g., "What does the `does not contain` operator do?"

## Suggested New Questions (One Per Category)

Use these as additions to the pool; each is written to avoid ambiguity and keep a single correct choice.

- Category: Application.cfc Framework & Lifecycle
  Question: "Which Application.cfc setting enables session management?"
  Options: "this.sessionManagement = true", "this.enableSession = true", "this.useSessions = true", "this.session = true"
  Correct: "this.sessionManagement = true"

- Category: Variable Scopes
  Question: "Which scope stores data for a single request and is shared across included templates?"
  Options: "request", "variables", "local", "application"
  Correct: "request"

- Category: Database Operations
  Question: "Which cfqueryparam attribute sets the SQL data type?"
  Options: "cfsqltype", "sqltype", "datatype", "type"
  Correct: "cfsqltype"

- Category: Data Structures - Lists, Arrays, Structs, Queries
  Question: "What function returns the number of keys in a struct?"
  Options: "structCount()", "structLen()", "structSize()", "structKeys()"
  Correct: "structCount()"

- Category: Looping Constructs
  Question: "Which attribute specifies the query to iterate in <cfloop>?"
  Options: "query", "from", "items", "list"
  Correct: "query"

- Category: Branching - cfif, cfswitch
  Question: "Which tag evaluates multiple cases for a single expression?"
  Options: "<cfswitch>", "<cfif>", "<cfcase>", "<cfelseif>"
  Correct: "<cfswitch>"

- Category: Code Reuse - cfinclude, cfmodule, custom tags
  Question: "Inside a custom tag, which scope contains passed attributes?"
  Options: "attributes", "arguments", "variables", "caller"
  Correct: "attributes"

- Category: Caching
  Question: "Which function removes a cached item by key?"
  Options: "cacheRemove()", "cacheDelete()", "cacheClear()", "cacheEvict()"
  Correct: "cacheRemove()"

- Category: Data Types & NULL Handling
  Question: "Which function checks whether a value is a valid date/time?"
  Options: "isDate()", "isTime()", "isDateTime()", "isValidDate()"
  Correct: "isDate()"

- Category: PDF Handling
  Question: "Which cfpdf action extracts text from a PDF?"
  Options: "extracttext", "gettext", "readtext", "text"
  Correct: "extracttext"

- Category: OOP & Components
  Question: "What method name is commonly used as a CFC constructor?"
  Options: "init()", "construct()", "create()", "new()"
  Correct: "init()"
