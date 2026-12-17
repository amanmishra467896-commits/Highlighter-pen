# Highlighter-pen
import 'package:flutter/material.dart';
import 'package:flutter_overlay_window/flutter_overlay_window.dart';

void main() {
  WidgetsFlutterBinding.ensureInitialized();
  runApp(const MyApp());
}

// Entry point for the floating overlay window
@pragma("vm:entry-point")
void overlayMain() {
  WidgetsFlutterBinding.ensureInitialized();
  runApp(
    const MaterialApp(
      debugShowCheckedModeBanner: false,
      home: HighlighterOverlay(),
    ),
  );
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Highlighter Pen',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.amber),
        useMaterial3: true,
      ),
      home: const HomePage(),
    );
  }
}

class HomePage extends StatefulWidget {
  const HomePage({super.key});

  @override
  State<HomePage> createState() => _HomePageState();
}

class _HomePageState extends State<HomePage> {
  bool _isPermissionGranted = false;

  @override
  void initState() {
    super.initState();
    _checkPermission();
  }

  Future<void> _checkPermission() async {
    final status = await FlutterOverlayWindow.isPermissionGranted();
    setState(() => _isPermissionGranted = status);
  }

  Future<void> _requestPermission() async {
    await FlutterOverlayWindow.requestPermission();
    await _checkPermission();
  }

  Future<void> _startOverlay() async {
    if (!_isPermissionGranted) {
      await _requestPermission();
      if (!_isPermissionGranted) return;
    }

    final isActive = await FlutterOverlayWindow.isActive();
    if (!isActive) {
      await FlutterOverlayWindow.showOverlay(
        enableDrag: false,
        overlayTitle: "Highlighter Pen Active",
        overlayContent: "Tap X on the toolbar to close",
        flag: OverlayFlag.defaultFlag,
        visibility: NotificationVisibility.visibilityPublic,
        height: WindowSize.matchParent,
        width: WindowSize.matchParent,
      );
    }
  }

  Future<void> _stopOverlay() async {
    await FlutterOverlayWindow.closeOverlay();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Floating Highlighter'),
        centerTitle: true,
      ),
      body: Padding(
        padding: const EdgeInsets.all(24.0),
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: [
            Icon(
              Icons.highlight,
              size: 72,
              color: Colors.amber.shade700,
            ),
            const SizedBox(height: 16),
            Text(
              _isPermissionGranted
                  ? 'Overlay Permission: Granted'
                  : 'Overlay Permission: Not Granted',
              textAlign: TextAlign.center,
              style: TextStyle(
                fontSize: 16,
                fontWeight: FontWeight.bold,
                color: _isPermissionGranted ? Colors.green : Colors.red,
              ),
            ),
            const SizedBox(height: 32),
            if (!_isPermissionGranted)
              ElevatedButton.icon(
                onPressed: _requestPermission,
                icon: const Icon(Icons.security),
                label: const Text('Grant Overlay Permission'),
              ),
            const SizedBox(height: 12),
            ElevatedButton.icon(
              onPressed: _startOverlay,
              style: ElevatedButton.styleFrom(
                backgroundColor: Colors.amber.shade600,
                foregroundColor: Colors.black,
                padding: const EdgeInsets.symmetric(vertical: 14),
              ),
              icon: const Icon(Icons.play_arrow),
              label: const Text('Start Highlighter Overlay'),
            ),
            const SizedBox(height: 12),
            OutlinedButton.icon(
              onPressed: _stopOverlay,
              icon: const Icon(Icons.stop),
              label: const Text('Stop Overlay'),
            ),
          ],
        ),
      ),
    );
  }
}

class _Stroke {
  final List<Offset> points;
  final Color color;
  final double strokeWidth;

  _Stroke({
    required this.points,
    required this.color,
    required this.strokeWidth,
  });
}

class HighlighterOverlay extends StatefulWidget {
  const HighlighterOverlay({super.key});

  @override
  State<HighlighterOverlay> createState() => _HighlighterOverlayState();
}

class _HighlighterOverlayState extends State<HighlighterOverlay> {
  final List<_Stroke> _strokes = [];
  _Stroke? _currentStroke;
  Color _selectedColor = Colors.yellow;
  bool _isDrawingMode = true;

  @override
  Widget build(BuildContext context) {
    return Material(
      color: Colors.transparent,
      child: Stack(
        children: [
          // Full-screen drawing canvas
          if (_isDrawingMode)
            GestureDetector(
              onPanStart: (details) {
                setState(() {
                  _currentStroke = _Stroke(
                    points: [details.localPosition],
                    color: _selectedColor.withOpacity(0.4),
                    strokeWidth: 18.0,
                  );
                  _strokes.add(_currentStroke!);
                });
              },
              onPanUpdate: (details) {
                setState(() {
                  _currentStroke?.points.add(details.localPosition);
                });
              },
              onPanEnd: (_) {
                _currentStroke = null;
              },
              child: CustomPaint(
                size: Size.infinite,
                painter: _HighlighterPainter(strokes: _strokes),
              ),
            )
          else
            IgnorePointer(
              child: CustomPaint(
                size: Size.infinite,
                painter: _HighlighterPainter(strokes: _strokes),
              ),
            ),

          // Floating toolbar at the top
          Positioned(
            top: 40,
            left: 16,
            right: 16,
            child: Center(
              child: Container(
                padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 6),
                decoration: BoxDecoration(
                  color: Colors.black.withOpacity(0.85),
                  borderRadius: BorderRadius.circular(30),
                ),
                child: Row(
                  mainAxisSize: MainAxisSize.min,
                  children: [
                    _colorDot(Colors.yellow),
                    _colorDot(Colors.greenAccent),
                    _colorDot(Colors.pinkAccent),
                    _colorDot(Colors.cyanAccent),
                    const SizedBox(width: 8),
                    // Undo last stroke
                    IconButton(
                      icon: const Icon(Icons.undo, color: Colors.white, size: 20),
                      tooltip: 'Undo',
                      onPressed: () {
                        if (_strokes.isNotEmpty) {
                          setState(() => _strokes.removeLast());
                        }
                      },
                    ),
                    // Clear all strokes
                    IconButton(
                      icon: const Icon(Icons.delete_outline,
                          color: Colors.white, size: 20),
                      tooltip: 'Clear',
                      onPressed: () => setState(() => _strokes.clear()),
                    ),
                    // Close overlay
                    IconButton(
                      icon: const Icon(Icons.close,
                          color: Colors.redAccent, size: 22),
                      tooltip: 'Close',
                      onPressed: () => FlutterOverlayWindow.closeOverlay(),
                    ),
                  ],
                ),
              ),
            ),
          ),
        ],
      ),
    );
  }

  Widget _colorDot(Color color) {
    final isSelected = _selectedColor == color;
    return GestureDetector(
      onTap: () => setState(() => _selectedColor = color),
      child: Container(
        margin: const EdgeInsets.symmetric(horizontal: 4),
        width: isSelected ? 26 : 20,
        height: isSelected ? 26 : 20,
        decoration: BoxDecoration(
          color: color,
          shape: BoxShape.circle,
          border: isSelected ? Border.all(color: Colors.white, width: 2.5) : null,
        ),
      ),
    );
  }
}

class _HighlighterPainter extends CustomPainter {
  final List<_Stroke> strokes;

  _HighlighterPainter({required this.strokes});

  @override
  void paint(Canvas canvas, Size size) {
    for (final stroke in strokes) {
      final paint = Paint()
        ..color = stroke.color
        ..strokeCap = StrokeCap.round
        ..strokeJoin = StrokeJoin.round
        ..strokeWidth = stroke.strokeWidth
        ..style = PaintingStyle.stroke;

      if (stroke.points.length < 2) continue;

      final path = Path()..moveTo(stroke.points[0].dx, stroke.points[0].dy);
      for (int i = 1; i < stroke.points.length; i++) {
        path.lineTo(stroke.points[i].dx, stroke.points[i].dy);
      }
      canvas.drawPath(path, paint);
    }
  }

  @override
  bool shouldRepaint(covariant _HighlighterPainter oldDelegate) => true;
}
