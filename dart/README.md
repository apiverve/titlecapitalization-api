# Title Case Converter API - Dart/Flutter Client

Title Case Converter formats text strings into specific editorial style guidelines and capitalization standards. Send raw headline text and a chosen rule set like APA, Chicago, or AP to receive properly capitalized copy.

[![pub package](https://img.shields.io/pub/v/apiverve_titlecapitalization.svg)](https://pub.dev/packages/apiverve_titlecapitalization)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

This is the Dart/Flutter client for the [Title Case Converter API](https://apiverve.com/marketplace/titlecapitalization?utm_source=dart&utm_medium=referral&utm_content=readme).

## Installation

Add this to your `pubspec.yaml`:

```yaml
dependencies:
  apiverve_titlecapitalization: ^1.2.7
```

Then run:

```bash
dart pub get
# or for Flutter
flutter pub get
```

## Usage

```dart
import 'package:apiverve_titlecapitalization/apiverve_titlecapitalization.dart';

void main() async {
  final client = TitlecapitalizationClient('YOUR_API_KEY');

  try {
    final response = await client.execute({
      'text': 'comprehensive analysis of quarterly financial performance and strategic initiatives for sustainable growth',
      'style': 'title-case'
    });

    print('Status: ${response.status}');
    print('Data: ${response.data}');
  } catch (e) {
    print('Error: $e');
  }
}
```

## Response

```json
{
  "status": "ok",
  "error": null,
  "data": {
    "style": "title-case",
    "text": "Comprehensive Analysis of Quarterly Financial Performance and Strategic Initiatives for Sustainable Growth"
  }
}
```

## API Reference

- **API Home:** [Title Case Converter API](https://apiverve.com/marketplace/titlecapitalization?utm_source=dart&utm_medium=referral&utm_content=readme)
- **Documentation:** [docs.apiverve.com/ref/titlecapitalization](https://docs.apiverve.com/ref/titlecapitalization?utm_source=dart&utm_medium=referral&utm_content=readme)

## Authentication

All requests require an API key. Get yours at [apiverve.com](https://apiverve.com?utm_source=dart&utm_medium=referral&utm_content=readme).

## License

MIT License - see [LICENSE](LICENSE) for details.

---

Built with Dart for [APIVerve](https://apiverve.com?utm_source=dart&utm_medium=referral&utm_content=readme)
