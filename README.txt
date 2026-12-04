ForexMate V.1 — Android prototype source

WHAT IS INCLUDED
- A responsive gold-focused ForexMate prototype screen.
- Android WebView wrapper project source.
- XAUUSDm, H1/M15 and 0.5% risk are shown as project settings.

IMPORTANT LIMITATIONS
- This is NOT a compiled APK.
- No live price feed, MT5 bridge, signal engine, economic-calendar feed or order execution is connected.
- The screen deliberately shows NO TRADE rather than inventing prices or signals.
- Do not use this prototype to make live trading decisions.

BUILD REQUIREMENTS
- Android Studio (current stable) and Android SDK Platform 35.
- Open this folder in Android Studio, allow Gradle sync, then Build > Build Bundle(s) / APK(s) > Build APK(s).
- The generated APK will be under app/build/outputs/apk/debug/.
- Review and test the app on a spare/demo device before use.

NEXT DEVELOPMENT MILESTONES
1. Add a trusted XAUUSDm market-data feed.
2. Implement and validate the H1/M15 strategy with historical data.
3. Add a reliable USD economic calendar and news lockout.
4. Add an MT5 bridge with authentication handled securely.
5. Keep automated execution disabled until extensive demo testing is complete.
