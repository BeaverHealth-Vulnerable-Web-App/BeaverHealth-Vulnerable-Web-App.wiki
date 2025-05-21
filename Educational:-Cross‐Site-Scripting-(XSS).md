# Educational: Cross-Site Scripting (XSS)

## Table of Contents

1. [What is Cross Site Scripting?](#WiXSS)
    1. [Stored XSS](#SXSS)
    2. [Reflective XSS](#RXSS)
2. [What Causes XSS?](#WCXSS)
3. [Mitigations](#Mit)
    1. [Output Encoding](#OE)
    2. [HTML Sanitization](#HTMLS)
    3. [Safe Sinks](#SS)
4. [Example Demonstration](#ED)
    1. [resources/views/feedback/index.blade.php](#index)
    2. [app/Services/FeedbackService.php](#FS)
    3. [Vulnerable State](#VS)
    4. [Secure State](#SecS)
5. [References](#Ref)

<a id="WiXSS"></a>
## What is Cross-Site Scripting (XSS)

Cross-Site Scripting (XSS for short) are a type of injection attack (where an attacker can insert malicious code or commands that will be executed by the vulnerable program) where malicious code is injected into a trusted webpage typically in the form of browser side scripts. Typically, the programming language that is used for this attack is Javascript as it is one of the only programming languages that can be run on the browser side. There are several types of XSS but for our purposes for this documentation it will only go over Stored and Reflected XSS.

<a id="SXSS"></a>
### Stored XSS

When talking about Stored XSS, the injected malicious Javascript code will be **persistent** on the on the target servers, such as in a database so that when a normal user loads the page and this malicious data is retrieved, the code within the data is executed within their browser.

<a id="RXSS"></a>
### Reflective XSS

On the other hand with Reflective XSS, this is when malicious code is reflected off of the web server like an error message, **search result**, or any other response that includes some or all of the input sent to the server as part of the request making it **non-persistent** on the webpage itself.

<a id="WCXSS"></a>
## What Causes XSS?

XSS is typically caused by a lack of user input validation or sanitization on input fields on the webpage through a web request when data is entered or when malicious content is included in dynamic content.

<a id="Mit"></a>
## Mitigations

Luckily when talking about modern web frameworks' mitigations for XSS many of these frameworks heavily steer developers towards good security practices with techniques lke templating, auto-escaping, and more. Do note, however, to make sure that when you are developing your web application that you know how your framework prevents XSS and where said security feature has gaps as there will be times where you have to do sanitization of user data.

If you need to sanitize the input data then you have several primary defense options to choose like HTML Sanitization, Output Encoding, and Safe Sinks.

<a id="OE"></a>
### Output Encoding

If you need to display data that a user typed in then this is the recommended option. This option takes data that could be interpreted as code and encodes it to be interpreted as text like turning `<` into `&lt;`. You want to look up your framework's and templating engine's automatic encoding and escaping functions as those will be the most secure. Another consideration is making sure that you pick the right output encoding method as there are HTML, JS, URLs, and CSS contexts where malicious code can reside and using the wrong one can not cover every case that is needed for your application.

<a id="HTMLS"></a>
### HTML Sanitization

If you have a case where users should have the ability to change the styling or structure of contents, via a What You See Is What You Get (WYSIWYG) editor, then you can use HTML Sanitization functions that strip dangerous HTML from a variable and return a safe string of HTML. OWASP recommends [DOMPurify](https://github.com/cure53/DOMPurify) as a tool to achieve this though frameworks have other functions to do this same sanitization.

<a id="SS"></a>
### Safe Sinks

XSS sinks are specific points in your application where data gets inserted into rendered HTML or JavaScript. There are three typical places that sinks usually occur like in the DOM if not using manipulation methods like `textContent` or `innerText`, templating engine outputs where variables get rendered, and where JavaScript code dynamically generates content based on the user input.

<a id="ED"></a>
## Example Demonstration

For this example, we will see the Patient Feedback page and how it is vulnerable and then secured through Output Encoding. The code shown below is what will be talked about in the following sections.

<a id="index"></a>
### resources/views/feedback/index.blade.php

This file is the main template file for the Patient Feedback page and the snippets below show how outputting something to the screen is important. Within Laravel, there is a templating engine called **Blade** which has two ways to output variables that you defined being `{{ variable_name }}` or `{!! variable_name !!}`. `{{ variable_name }}` is the standard that should always be used as it HTML encodes the data within the variable so that attacks like XSS are prevented. However, the code here uses `{!! variable_name !!}` that outputs the data within the variable without any encoding or sanitization which allows for attacks like XSS.

Lines 54-63:

```php
@if(isset($search_name))
    <div>
        <h4>Showing results for: {!! $search_name !!}</h4>
    </div>
    <div>
        <a href="{{ route('feedback') }}">
            See All Posts
        </a>
    </div>
@endif
```

Lines 65-89:

```php
<div>
        <div>
            Comments
        </div>
        <div>
            @if($feedback->count() > 0)
            @foreach($feedback as $comment)
            <div>
                <h5>
                    @if($comment->patient)
                    {{ $comment->patient->first_name }} {{ $comment->patient->last_name }}
                    @endif
                </h5>
                <p>{!! $comment->feedback !!}</p>
                <br>
                <small>Posted on: {{ $comment->created_at->format('M d, Y H:i') }}</small>
            </div>
            @endforeach
            @else
            <p>No comments found.</p>
            @endif
        </div>
    </div>
</div>
```

<a id="FS"></a>
### app/Services/FeedbackService.php

This file is the functional back end code for the Patient Feedback page.

Lines 18-22:

```php
private function processInput(string $userInput, bool $useRaw): string
{
    return $useRaw ? $userInput : e($userInput);
}
```

Lines 41-61:

```php
public function storeFeedback(FeedbackCommentRequest $request)
{
    $xssStoredOn = auth()->user()->xss_stored_on;
    $patientId = $request->input('patient_id');
    $rawFeedback = $request->input('feedback');
    $processedFeedback = $this->processInput($rawFeedback, $xssStoredOn);

    $this->logger->info('Patient feedback stored', [
        'patient_id'         => $patientId,
        'raw_feedback'       => $rawFeedback,
        'processed_feedback' => $processedFeedback,
        'xss_stored_on'      => $xssStoredOn
    ]);

    PatientFeedback::create([
        'patient_id' => $patientId,
        'feedback' => $processedFeedback,
        'is_vulnerable' => $xssStoredOn
    ]);
}
```

Lines 62-81:

```php
public function searchFeedback(FeedbackSearchRequest $request)
{
    $xssReflectedOn = auth()->user()->xss_reflected_on;
    $rawSearchTerm = $request->input('search_name');
    $processedSearchTerm = $this->processInput($rawSearchTerm, $xssReflectedOn);

    $this->logger->info('Patient feedback searched', [
        'raw_search_term'       => $rawSearchTerm,
        'processed_search_term' => $processedSearchTerm,
        'xss_reflected_on'      => $xssReflectedOn
    ]);

    $feedback = PatientFeedback::whereHas('patient', function ($query) use ($processedSearchTerm) {
        $query->where('first_name', 'like', "%{$processedSearchTerm}%")
            ->orWhere('last_name', 'like', "%{$processedSearchTerm}%");
    })->orderBy('created_at', 'desc')->get();
    $this->sanitizeStoredFeedback($feedback); // Sanitized so that it doesn't interfere with the Reflective XSS
    return [['feedback' => $feedback, 'patients' => Patient::all()], $processedSearchTerm];
}
```

<a id="VS"></a>
### Vulnerable State

When an attacker inputs an XSS exploit script like `<script>alert("Malicious Script");</script>` when the application is in the vulnerable state:

1. **Stored XSS scenario**:
    - When `$xssStoredOn` is `true` in the `storeFeedback()` method:
        - The `processInput()` function returns the raw input (`$userInput`) without sanitization since the HTML encode function `e()` is not called
        - The script is stored as-is in the database through the `PatientFeedback::create()` method
        - When the page is viewed, the script is rendered directly in the browser through `{!! $comment->feedback !!}` in the view
        - The malicious JavaScript executes in the visitor's browser context, displaying an alert with "Malicious Script"

2. **Reflected XSS scenario**:
    - When `$xssReflectedOn` is `true` in the `searchFeedback()` method:
        - The `processInput()` function passes the raw search term without sanitization since the HTML encode function `e()` is not called
        - The unsanitized search term is returned to the controller and then passed to the view
        - The script is reflected back to the user through `{!! $search_name !!}` in the view
        - The malicious JavaScript executes immediately when the search results page loads

<a id="SecS"></a>
### Secure State

In the secure state as implemented in the provided code:

1. **Stored XSS prevention**:
    - When `$xssStoredOn` is `false` in the `storeFeedback()` method:
        - The `processInput()` function applies Laravel's `e()` function to the input
        - The `e()` function converts special characters to HTML entities (e.g., `<` becomes `&lt;`)
        - The sanitized version is stored in the database
        - When displayed through `{!! $comment->feedback !!}`, the HTML entities are rendered as text
        - The script appears as visible text instead of executing

2. **Reflected XSS prevention**:
    - When `$xssReflectedOn` is `false` in the `searchFeedback()` method:
        - The search term is sanitized using the `e()` function through `processInput()`
        - The sanitized search term is used for database queries and returned to the view
        - When the search term is displayed using `{!! $search_name !!}`, it shows as harmless text
        - The script tags and JavaScript are visible as plain text rather than being executed

<a id="Ref"></a>
## References

[OWASP XSS](https://owasp.org/www-community/attacks/xss/)

[OWASP XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)

[StackHawk XSS Examples and Prevention](https://www.stackhawk.com/blog/laravel-xss/)
