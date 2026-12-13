---
layout: default
title: Flutter Code Snippets
no_ads: true
permalink: /snippets/
snippet_tabs: true
---

# Flutter Code Snippets

<section class="snippet-intro" aria-labelledby="snippet-intro-title">
  <p class="snippet-intro-eyebrow">Flutter snippets · Ready to use</p>
  <h2 id="snippet-intro-title">Build faster with practical Flutter code</h2>
  <p class="snippet-intro-description">Choose a pattern, copy it into your project, and make it your own. Each example is a focused starting point for real apps.</p>
  <div class="snippet-intro-steps" aria-label="How to use these snippets">
    <span>Choose a pattern</span>
    <span>Copy the code</span>
    <span>Make it yours</span>
  </div>
</section>

<div class="snippet-tabs" markdown="1">
  <label class="snippet-search-label" for="snippetSearch">Find a snippet</label>
  <input id="snippetSearch" class="snippet-search" type="search" placeholder="Search snippets by name or code…" autocomplete="off">
  <div class="snippet-tablist" role="tablist" aria-label="Code snippet categories">
    <button id="tab-layout" class="snippet-tab is-active" type="button" role="tab" aria-selected="true" aria-controls="panel-layout" tabindex="0">Layout</button>
    <button id="tab-async" class="snippet-tab" type="button" role="tab" aria-selected="false" aria-controls="panel-async" tabindex="-1">Async UI</button>
    <button id="tab-forms" class="snippet-tab" type="button" role="tab" aria-selected="false" aria-controls="panel-forms" tabindex="-1">Forms</button>
    <button id="tab-ai" class="snippet-tab snippet-tab-ai" type="button" role="tab" aria-selected="false" aria-controls="panel-ai" tabindex="-1">AI <span class="snippet-featured-badge">✦ Featured</span></button>
  </div>
  <div class="snippet-navigation" aria-label="Snippet navigation">
    <button class="snippet-previous" type="button">← Previous</button>
    <span class="snippet-counter" aria-live="polite"></span>
    <span class="snippet-dots" aria-hidden="true"></span>
    <button class="snippet-next" type="button">Next →</button>
  </div>

<section id="panel-layout" class="snippet-panel" role="tabpanel" aria-labelledby="tab-layout" tabindex="0" markdown="1">
<h2>Responsive two-column layout</h2>

<p>Switch between side-by-side panels on wider screens and stacked panels on phones.</p>

```dart
LayoutBuilder(
  builder: (context, constraints) {
    final isWide = constraints.maxWidth >= 700;

    if (isWide) {
      return Row(
        children: [
          Expanded(child: ProfilePanel()),
          Expanded(child: DetailsPanel()),
        ],
      );
    }

    return Column(
      children: [ProfilePanel(), DetailsPanel()],
    );
  },
)
```

<hr class="snippet-divider">

<h3>Grid that adapts to available width</h3>

<p>Show more cards per row on wider screens while keeping the layout compact on phones.</p>

```dart
LayoutBuilder(
  builder: (context, constraints) {
    final columns = constraints.maxWidth >= 700 ? 3 : 2;

    return GridView.count(
      crossAxisCount: columns,
      shrinkWrap: true,
      physics: const NeverScrollableScrollPhysics(),
      children: products
          .map((product) => ProductCard(product: product))
          .toList(),
    );
  },
)
```

<hr class="snippet-divider">

<h3>Keep a floating button above the keyboard</h3>

<p>Use a <code>Stack</code> to anchor a primary action while the page content scrolls.</p>

```dart
Scaffold(
  body: Stack(
    children: [
      ListView(
        padding: const EdgeInsets.all(16),
        children: formFields,
      ),
      Positioned(
        right: 16,
        bottom: 16,
        child: FloatingActionButton.extended(
          onPressed: saveChanges,
          icon: const Icon(Icons.save),
          label: const Text('Save'),
        ),
      ),
    ],
  ),
)
```
<p class="snippet-related-article"><a href="{{ '/articles/building-responsive-layouts-flutter.html' | relative_url }}">Read the guide: Building Responsive Layouts That Actually Work on All Screen Sizes</a></p>
</section>

<section id="panel-async" class="snippet-panel" role="tabpanel" aria-labelledby="tab-async" tabindex="0" markdown="1">
<h2>Loading, success, and error states</h2>

<p>Handle the common states of a request in one place with <code>FutureBuilder</code>.</p>

```dart
FutureBuilder<User>(
  future: userFuture,
  builder: (context, snapshot) {
    if (snapshot.connectionState == ConnectionState.waiting) {
      return const Center(child: CircularProgressIndicator());
    }
    if (snapshot.hasError) {
      return const Text('Could not load user');
    }
    if (!snapshot.hasData) {
      return const Text('No user found');
    }
    return Text('Hello, ${snapshot.data!.name}');
  },
)
```

<hr class="snippet-divider">

<h3>Display a live stream</h3>

<p>Render incoming updates and handle loading, errors, and empty results with <code>StreamBuilder</code>.</p>

```dart
StreamBuilder<List<Message>>(
  stream: messagesStream,
  builder: (context, snapshot) {
    if (snapshot.hasError) {
      return const Text('Could not load messages');
    }
    if (!snapshot.hasData) {
      return const Center(child: CircularProgressIndicator());
    }
    if (snapshot.data!.isEmpty) {
      return const Text('No messages yet');
    }

    return ListView(
      children: snapshot.data!
          .map((message) => ListTile(title: Text(message.text)))
          .toList(),
    );
  },
)
```

<hr class="snippet-divider">

<h3>Refresh data when the user pulls down</h3>

<p>Wrap a scrollable result in <code>RefreshIndicator</code> to reload it on demand.</p>

```dart
RefreshIndicator(
  onRefresh: () async {
    setState(() {
      messagesFuture = fetchMessages();
    });
    await messagesFuture;
  },
  child: ListView.builder(
    physics: const AlwaysScrollableScrollPhysics(),
    itemCount: messages.length,
    itemBuilder: (context, index) =>
        ListTile(title: Text(messages[index].text)),
  ),
)
```
<p class="snippet-related-article"><a href="{{ '/articles/debounce-flutter-search.html' | relative_url }}">Read the guide: Build a Flutter Search Box That Stays Responsive</a></p>
</section>

<section id="panel-forms" class="snippet-panel" role="tabpanel" aria-labelledby="tab-forms" tabindex="0" markdown="1">
<h2>Validate before saving</h2>

<p>Keep input checks near their fields and save only after the form passes validation.</p>

```dart
final formKey = GlobalKey<FormState>();

Form(
  key: formKey,
  child: TextFormField(
    decoration: const InputDecoration(labelText: 'Email'),
    validator: (value) {
      if (value == null || !value.contains('@')) {
        return 'Enter a valid email';
      }
      return null;
    },
  ),
)

if (formKey.currentState!.validate()) {
  saveProfile();
}
```

<hr class="snippet-divider">

<h3>Require a selection</h3>

<p>Validate a dropdown field so the form cannot be submitted without a category.</p>

```dart
DropdownButtonFormField<String>(
  value: selectedCategory,
  decoration: const InputDecoration(labelText: 'Category'),
  items: categories
      .map(
        (category) => DropdownMenuItem(
          value: category,
          child: Text(category),
        ),
      )
      .toList(),
  validator: (value) =>
      value == null ? 'Choose a category' : null,
  onChanged: (value) {
    setState(() => selectedCategory = value);
  },
)
```

<hr class="snippet-divider">

<h3>Save only when the form is valid</h3>

<p>Show a progress state during submission and prevent duplicate saves.</p>

```dart
if (formKey.currentState!.validate() && !isSaving) {
  setState(() => isSaving = true);
  try {
    await saveProfile();
  } finally {
    if (mounted) setState(() => isSaving = false);
  }
}

FilledButton(
  onPressed: isSaving ? null : submitForm,
  child: isSaving
      ? const CircularProgressIndicator()
      : const Text('Save profile'),
)
```
<p class="snippet-related-article"><a href="{{ '/articles/helpful-flutter-form-validation.html' | relative_url }}">Read the guide: Flutter Form Validation That Feels Helpful, Not Hostile</a></p>
</section>
<section id="panel-ai" class="snippet-panel" role="tabpanel" aria-labelledby="tab-ai" tabindex="0" markdown="1">
<h2 data-snippet-filter="chat">Send a chat request with Gemini</h2>
<p data-snippet-filter="chat">Keep the API key on a trusted server in production; this client example assumes a configured service.</p>

```dart
final response = await GeminiService.instance.generateContent(
  'Suggest three names for a plant care app.',
);

final answer = response.text ?? 'No response received';
```

<hr class="snippet-divider">

<h3 data-snippet-filter="structured">Parse structured AI output safely</h3>
<p data-snippet-filter="structured">Ask for JSON, then validate fields before using model generated values.</p>

```dart
final decoded = jsonDecode(response.text!) as Map<String, dynamic>;
final title = decoded['title'];
final score = decoded['score'];

if (title is String && score is num) {
  showSuggestion(title, score.toDouble());
}
```

<hr class="snippet-divider">

<h3 data-snippet-filter="chat">Add a retry limit to AI requests</h3>
<p data-snippet-filter="chat">Retry transient failures with a short delay and stop after a fixed number of attempts.</p>

```dart
Future<T> retryAiRequest<T>(Future<T> Function() request) async {
  const maxAttempts = 3;
  for (var attempt = 0; ; attempt++) {
    try {
      return await request();
    } catch (_) {
      if (attempt + 1 >= maxAttempts) rethrow;
      await Future<void>.delayed(
        Duration(milliseconds: 300 * (attempt + 1)),
      );
    }
  }
}
```

<hr class="snippet-divider">

<h3 data-snippet-filter="chat">Cancel an AI request that takes too long</h3>
<p data-snippet-filter="chat">Set a timeout so the interface can recover from a stalled generation request.</p>

```dart
try {
  final response = await GeminiService.instance
      .generateContent(prompt)
      .timeout(const Duration(seconds: 30));

  showAnswer(response.text ?? 'No response received');
} on TimeoutException {
  showError('The request took too long. Please try again.');
}
```
<p class="snippet-related-article"><a href="{{ '/articles/build-ai-chat-ui-flutter.html' | relative_url }}">Read the guide: Build an AI Chat Interface in Flutter Without Overengineering</a> · <a href="{{ '/articles/validate-ai-output-flutter.html' | relative_url }}">Validate AI output in Flutter</a></p>
</section>
</div>
