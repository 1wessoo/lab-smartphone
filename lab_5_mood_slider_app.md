**Name:** waseem gber

**St Id:** 202230017

**Course:** Smartphone Programming Lab

# Lab 5: Mood Slider App

## Code

```
import 'package:flutter/material.dart';

void main() {
  runApp(const MoodSliderApp());
}

class MoodSliderApp extends StatelessWidget {
  const MoodSliderApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'Mood Slider App',
      theme: ThemeData(
        primarySwatch: Colors.purple,
        colorScheme: ColorScheme.fromSeed(
          seedColor: Colors.purple,
          primary: Colors.purple,
        ),
        useMaterial3: false,
      ),
      home: const MoodPage(),
    );
  }
}

class MoodData {
  final String name;
  final IconData icon;
  final Color color;
  final String colorName;

  const MoodData({
    required this.name,
    required this.icon,
    required this.color,
    required this.colorName,
  });
}

class MoodPage extends StatefulWidget {
  const MoodPage({super.key});

  @override
  State<MoodPage> createState() => _MoodPageState();
}

class _MoodPageState extends State<MoodPage> {
  static const double _iconSize = 80.0;
  static const double _textSize = 28.0;

  static const List<MoodData> _moods = [
    MoodData(
      name: 'Very Sad',
      icon: Icons.sentiment_very_dissatisfied,
      color: Colors.red,
      colorName: 'Red',
    ),
    MoodData(
      name: 'Sad',
      icon: Icons.sentiment_dissatisfied,
      color: Colors.deepOrange,
      colorName: 'Orange',
    ),
    MoodData(
      name: 'Neutral',
      icon: Icons.sentiment_neutral,
      color: Colors.amber,
      colorName: 'Amber',
    ),
    MoodData(
      name: 'Happy',
      icon: Icons.sentiment_satisfied,
      color: Colors.lightGreen,
      colorName: 'Light Green',
    ),
    MoodData(
      name: 'Very Happy',
      icon: Icons.sentiment_very_satisfied,
      color: Colors.green,
      colorName: 'Green',
    ),
  ];

  double _sliderValue = 4.0;

  MoodData get _currentMood => _moods[_sliderValue.round()];

  String _formatNumber(double value) {
    return value == value.roundToDouble()
        ? value.toStringAsFixed(1)
        : value.toString();
  }

  @override
  Widget build(BuildContext context) {
    final mood = _currentMood;

    return Scaffold(
      appBar: AppBar(
        title: const Text('Mood Slider App'),
        backgroundColor: Colors.purple,
        foregroundColor: Colors.white,
      ),
      body: Padding(
        padding: const EdgeInsets.all(20.0),
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Icon(
              mood.icon,
              size: _iconSize,
              color: mood.color,
            ),
            const SizedBox(height: 12),
            Text(
              mood.name,
              style: TextStyle(
                fontSize: _textSize,
                fontWeight: FontWeight.bold,
                color: mood.color,
              ),
            ),
            const SizedBox(height: 28),
            Slider(
              value: _sliderValue,
              min: 0.0,
              max: 4.0,
              divisions: 4,
              label: _sliderValue.toStringAsFixed(1),
              activeColor: Colors.purple,
              thumbColor: Colors.purple,
              onChanged: (double newValue) {
                setState(() {
                  _sliderValue = newValue;
                });
              },
            ),
            const SizedBox(height: 24),
            Center(
              child: Container(
                width: 230,
                margin: const EdgeInsets.all(8.0),
                padding: const EdgeInsets.symmetric(
                  horizontal: 14.0,
                  vertical: 12.0,
                ),
                decoration: BoxDecoration(
                  color: Colors.red.shade50,
                  borderRadius: BorderRadius.circular(10.0),
                  border: Border.all(color: Colors.green.shade200),
                ),
                child: Column(
                  mainAxisSize: MainAxisSize.min,
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    const Text(
                      'Summary:',
                      style: TextStyle(
                        fontSize: 15,
                        fontWeight: FontWeight.bold,
                        color: Colors.purple,
                      ),
                    ),
                    const SizedBox(height: 8),
                    Text(
                      'Slider Value: ${_sliderValue.toStringAsFixed(1)}',
                      style: const TextStyle(fontSize: 13),
                    ),
                    const SizedBox(height: 4),
                    Text(
                      'Mood: ${mood.name}',
                      style: const TextStyle(fontSize: 13),
                    ),
                    const SizedBox(height: 4),
                    Text(
                      'Icon Color: ${mood.colorName}',
                      style: const TextStyle(fontSize: 13),
                    ),
                    const SizedBox(height: 4),
                    Text(
                      'Icon Size: ${_formatNumber(_iconSize)}',
                      style: const TextStyle(fontSize: 13),
                    ),
                    const SizedBox(height: 4),
                    Text(
                      'Text Size: ${_formatNumber(_textSize)}',
                      style: const TextStyle(fontSize: 13),
                    ),
                  ],
                ),
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```

## Output Preview

* **App Title:** Mood Slider App
* **AppBar:** Mood Slider App (Purple background, white text)
* **Main Display:**
  * **Icon:** Happy face icon (`Icons.sentiment_very_satisfied`) in Green (`size: 80.0`)
  * **Mood Label:** `Very Happy` (Bold Green, `size: 28.0`)
  * **Slider:** Interactive purple slider set to `4.0` (Range: `0.0` to `4.0` with 4 divisions)
* **Summary Box:**
  * **Slider Value:** `4.0`
  * **Mood:** `Very Happy`
  * **Icon Color:** `Green`
  * **Icon Size:** `80.0`
  * **Text Size:** `28.0`