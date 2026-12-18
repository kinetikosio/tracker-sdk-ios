# Screens you can copy

[← Kinetikos Tracker SDK for iOS](../README.md)

Ready-made SwiftUI screens and cards for what the SDK does, in the style of Kinetikos' own tracKer app. Copy the files you need into your app, then change the wording and the look to fit it ([Use your own brand](#2-use-your-own-brand)). Each block below is a whole Swift file. They use only the SDK's public API ([Using the SDK](using-the-sdk.md)), plus the Kinetikos endpoints that a participant token can read ([The Kinetikos API](#9-the-kinetikos-api)). The pictures show each one in light and dark mode, for a participant who hasn't given Consent yet, with sample figures from Kinetikos.

| File | Shows | Built on |
|---|---|---|
| `TrackerTheme.swift` | Colours, shapes and fonts; the card, button and capsule they share | — |
| `TrackerModel.swift` | Keeps what the screens show up to date | `statusUpdates`, `events`, `recordedTime` |
| `TrackerConsentView.swift` | The Consent Text, the declaration to tick, then the Motion & Fitness prompt | `consentDocument`, `giveConsent`, `requestPermissions`, `startTracking` |
| `TrackerNotice.swift` | A banner when nothing is being recorded, and a status capsule | `status.state` |
| `TodayCards.swift` | Today's recorded time, a "Record a walk" card, the last seven days | `recordedTime` |
| `WalkSessionView.swift` | A free walk or the 6-minute walk test: countdown ring, start/stop, outcome | `startWalkTest`, `startManualRecording`, `status.recording`, `walkTestFinished` |
| `SettingsSections.swift` | Cloud sync, permissions, consent and sign-out, a diagnostics report | `status.sync`, `syncNow`, `setAllowCellular`, `withdrawConsent`, `signOut`, `diagnostics` |
| `KinetikosAPI.swift` | Reads walk-test results, About You, Gait Vitals and the week's walking time with the participant token | `GET /v1/walk-tests`, `GET`/`PUT /v1/profile/demographics`, `GET /v1/viz`, `GET /v1/stats/minutes/daily` |
| `WalkTestResultsCard.swift` | The latest walk-test results | `KinetikosAPI` |
| `AboutYouSection.swift` | Date of birth, gender at birth, height and weight | `KinetikosAPI` |
| `GaitVitalsCard.swift` | Yesterday's walking against the person's usual range, one point per metric | `KinetikosAPI` |
| `WalkingPatternCards.swift` | When the person usually walks: by hour of the day and by day of the week | `KinetikosAPI` |
| `WalkingWeekCard.swift` | The last seven days' walking time, as Kinetikos analysed it | `KinetikosAPI`, `recordedTime` |
| `TrackerTabs.swift` | All of it together, in four tabs | everything above |

The recorded time on the [Today cards](#6-todays-activity-and-this-week) is counted on the phone, so it moves as soon as a walk is recorded, before upload. The cards built on `KinetikosAPI` show Kinetikos' own figures, which follow uploads and analysis.

## 1. Theme

Every template reads its colours and fonts from `TrackerTheme`. `.kinetikos` is the tracKer app's look, in light and dark mode.

```swift
// TrackerTheme.swift
import SwiftUI
import UIKit

/// How the Tracker screens look. `.kinetikos` is the tracKer app's look.
nonisolated struct TrackerTheme: Sendable {
    /// Buttons, toggles, the walk-test ring, and active walking in charts.
    var primary: Color
    /// The ring while a session is recording.
    var action: Color
    /// Background (passive) walking in charts.
    var passive: Color
    var success: Color
    var warning: Color
    var error: Color
    /// Behind a notice that nothing is being recorded.
    var alert: Color
    var screenBackground: Color
    var cardBackground: Color
    var text: Color
    var secondaryText: Color
    /// List section headers and footers.
    var sectionTitle: Color
    var separator: Color
    /// Behind the Consent screen, top-leading to bottom-trailing.
    var heroGradient: [Color]

    var cardRadius: CGFloat = 15
    var controlRadius: CGFloat = 12

    var titleFont: Font = .system(size: 18, weight: .medium)
    var bodyFont: Font = .system(size: 14)
    var emphasisFont: Font = .system(size: 14, weight: .medium)
    var captionFont: Font = .system(size: 13)
    var buttonFont: Font = .system(size: 14, weight: .semibold)
    var numberFont: Font = .system(size: 48, weight: .medium, design: .rounded)
    var timerFont: Font = .system(size: 52, weight: .light, design: .monospaced)
}

nonisolated extension TrackerTheme {
    /// The tracKer app's look.
    static let kinetikos = TrackerTheme(
        primary: Color(hex: 0x64C1B4),
        action: Color(light: 0x255986, dark: 0x6FA8DC),
        passive: Color(hex: 0x9FD3E8),
        success: Color(light: 0x45C195, dark: 0x5ED4AA),
        warning: Color(light: 0xFFBB7A, dark: 0xFFCC99),
        error: Color(light: 0xE8587A, dark: 0xF07A94),
        alert: Color(hex: 0x9E0B0F),
        screenBackground: Color(light: 0xF4F6F8, dark: 0x12283A),
        cardBackground: Color(light: 0xFDFEFF, dark: 0x143047),
        text: Color(light: 0x3C3C3C, dark: 0xFFFFFF),
        secondaryText: Color(light: 0x8A92A7, dark: 0xA0A8BC),
        sectionTitle: Color(light: 0x648198, dark: 0x64C1B4),
        separator: Color(light: 0xC4C8D3, dark: 0x4A4E57),
        heroGradient: [Color(hex: 0x035E96), Color(hex: 0x034066)]
    )
}

extension EnvironmentValues {
    @Entry var trackerTheme: TrackerTheme = .kinetikos
}

nonisolated extension Color {
    /// A colour from 0xRRGGBB.
    init(hex: UInt32) {
        self.init(light: hex, dark: hex)
    }

    /// A colour that changes with Dark Mode.
    init(light: UInt32, dark: UInt32) {
        self.init(uiColor: UIColor { traits in
            let hex = traits.userInterfaceStyle == .dark ? dark : light
            return UIColor(
                red: CGFloat((hex >> 16) & 0xFF) / 255,
                green: CGFloat((hex >> 8) & 0xFF) / 255,
                blue: CGFloat(hex & 0xFF) / 255,
                alpha: 1
            )
        })
    }
}

// MARK: - Shared pieces

/// The rounded card behind each block, with a soft shadow.
struct TrackerCard: ViewModifier {
    @Environment(\.trackerTheme) private var theme

    func body(content: Content) -> some View {
        content
            .padding(16)
            .frame(maxWidth: .infinity, alignment: .leading)
            .background(theme.cardBackground, in: RoundedRectangle(cornerRadius: theme.cardRadius))
            .shadow(color: .black.opacity(0.12), radius: 8, y: 2)
    }
}

extension View {
    func trackerCard() -> some View {
        modifier(TrackerCard())
    }
}

/// A full-width button in the primary colour.
struct TrackerButtonStyle: ButtonStyle {
    func makeBody(configuration: ButtonStyleConfiguration) -> some View {
        StyledButton(configuration: configuration)
    }

    private struct StyledButton: View {
        let configuration: ButtonStyleConfiguration
        @Environment(\.trackerTheme) private var theme
        @Environment(\.isEnabled) private var isEnabled

        var body: some View {
            configuration.label
                .font(theme.buttonFont)
                .foregroundStyle(.white)
                .frame(maxWidth: .infinity)
                .padding(.vertical, 14)
                .background(theme.primary, in: RoundedRectangle(cornerRadius: theme.controlRadius))
                .opacity(isEnabled ? (configuration.isPressed ? 0.85 : 1) : 0.5)
                .scaleEffect(configuration.isPressed ? 0.97 : 1)
                .animation(.easeInOut(duration: 0.15), value: configuration.isPressed)
        }
    }
}

/// A coloured dot and a short label.
struct TrackerCapsule: View {
    let text: String
    let color: Color

    var body: some View {
        HStack(spacing: 4) {
            Circle().fill(color).frame(width: 8, height: 8)
            Text(text).font(.subheadline.weight(.medium))
        }
        .padding(.horizontal, 12)
        .padding(.vertical, 4)
        .background(color.opacity(0.15), in: Capsule())
        .foregroundStyle(color)
    }
}

/// The app's page in iOS Settings, where the person turns Motion & Fitness on.
@MainActor func openAppSettings() {
    if let url = URL(string: UIApplication.openSettingsURLString) {
        UIApplication.shared.open(url)
    }
}
```

## 2. Use your own brand

Start from `.kinetikos` and change what differs, or build a `TrackerTheme` from scratch. Then set it once, at the root of your app:

![The Today cards with a made-up brand, in light and dark mode](../images/templates/own-brand.png)

```swift
// MyBrand.swift
import SwiftUI

extension TrackerTheme {
    static var myBrand: TrackerTheme {
        var theme = TrackerTheme.kinetikos
        theme.primary = Color(hex: 0x6C3CE9)
        theme.action = Color(light: 0x3B1E9A, dark: 0xA88BFF)
        theme.passive = Color(hex: 0xC9B8FF)
        theme.screenBackground = Color(light: 0xFFFFFF, dark: 0x000000)
        theme.cardBackground = Color(light: 0xF6F4FB, dark: 0x1C1C1E)
        theme.sectionTitle = Color(light: 0x6B6B78, dark: 0xA88BFF)
        theme.heroGradient = [Color(hex: 0x3B1E9A), Color(hex: 0x1B0C4D)]
        theme.cardRadius = 20
        theme.controlRadius = 20
        theme.titleFont = .custom("Inter-SemiBold", size: 18)
        theme.bodyFont = .custom("Inter-Regular", size: 14)
        return theme
    }
}

// In your App or root view:
//     TrackerTabs()
//         .environment(\.trackerTheme, .myBrand)
```

| Token | Paints |
|---|---|
| `primary` | Buttons, toggles, the walk-test ring at rest, active time in charts, "up to date" |
| `action` | The ring while recording, and status capsules while a session runs |
| `passive` | Background walking in "Recorded Time" |
| `warning`, `error`, `success` | Sync waiting, a discarded walk test or a stop button, a complete About You |
| `alert` | The banner that says nothing is being recorded |
| `screenBackground`, `cardBackground` | Behind the screens, and behind each card and list row |
| `text`, `secondaryText`, `sectionTitle`, `separator` | Text, labels, list headers, the empty ring and outlines |
| `heroGradient` | Behind the Consent screen |
| `cardRadius`, `controlRadius` | Corners of cards, and of buttons and the mode switch |
| fonts | Card titles, body, numbers, the timer |

The wording is yours too: every string is in the template, in English. If your app is localised, wrap them as you do the rest of your app. The Consent Text itself comes from the SDK, in English or Portuguese.

## 3. The model

One object follows the SDK for all the templates. Create it once, put it in the environment, and call `follow()` from your root view's `.task` (as `TrackerTabs` does in [Putting it together](#15-putting-it-together)).

```swift
// TrackerModel.swift
import SwiftUI
import TrackerSDK

/// What the Tracker screens show, kept up to date from the SDK.
@MainActor @Observable
final class TrackerModel {
    private(set) var status: TrackerStatus?
    private(set) var permissions = Tracker.permissions()
    /// The last seven days, today last.
    private(set) var recordedDays: [TrackerRecordedDay] = []
    /// How the last walk test ended, until another session starts.
    private(set) var walkTestOutcome: TrackerStatus.WalkTestOutcome?

    /// Uploads may use mobile data. Off by default: Wi-Fi only.
    var allowCellular = Tracker.allowCellular {
        didSet { Tracker.setAllowCellular(allowCellular) }
    }

    var motionGranted: Bool {
        permissions.allSatisfy { $0.state == .granted }
    }

    /// Follow the SDK for as long as the calling task runs.
    func follow() async {
        await withDiscardingTaskGroup { group in
            group.addTask { await self.followStatus() }
            group.addTask { await self.followEvents() }
        }
    }

    /// Re-read what may have changed while the app was away: a permission
    /// changed in iOS Settings, a new day.
    func refresh() async {
        permissions = Tracker.permissions()
        recordedDays = await Tracker.recordedTime(days: 7)
    }

    func startWalkTest() async -> Bool {
        walkTestOutcome = nil
        return await Tracker.startWalkTest()
    }

    func startManualRecording() async -> Bool {
        walkTestOutcome = nil
        return await Tracker.startManualRecording()
    }

    private func followStatus() async {
        for await new in Tracker.statusUpdates() {
            let old = status
            status = new
            permissions = Tracker.permissions()
            // A new recording, or one finished: the recorded time moved.
            if old?.sync.pendingCount != new.sync.pendingCount || old?.recording != new.recording {
                recordedDays = await Tracker.recordedTime(days: 7)
            }
        }
    }

    private func followEvents() async {
        for await event in Tracker.events() {
            if case .walkTestFinished(let outcome) = event {
                walkTestOutcome = outcome
            }
        }
    }
}
```

## 4. Consent

The Consent Text with its declaration to tick. "I agree" records the Consent, turns tracking on and asks for Motion & Fitness. If the person refuses the permission, the button takes them to iOS Settings, and the screen closes by itself once they turn it on. There's no Decline: closing the screen records nothing.

![The Consent screen, in light and dark mode](../images/templates/consent.png)

```swift
// TrackerConsentView.swift
import SwiftUI
import TrackerSDK

struct TrackerConsentView: View {
    /// Consent recorded and the permission granted.
    let onDone: () -> Void
    /// Close without consenting; nil hides the button.
    var onNotNow: (() -> Void)?

    @Environment(\.trackerTheme) private var theme
    @Environment(\.scenePhase) private var scenePhase
    @State private var agreed = false
    @State private var saving = false
    @State private var motionDenied = false
    @State private var problem: String?

    private let document = Tracker.consentDocument(
        locale: Locale.current.language.languageCode?.identifier ?? "en"
    )

    var body: some View {
        VStack(spacing: 24) {
            ScrollView {
                VStack(spacing: 24) {
                    Image(systemName: "figure.walk.motion")
                        .font(.system(size: 50))
                        .foregroundStyle(theme.warning)
                        .frame(width: 120, height: 120)
                        .background(.white.opacity(0.08), in: Circle())
                        .padding(.top, 32)

                    Text("Motion & Fitness")
                        .font(.system(size: 26, weight: .medium))

                    ForEach(document.text.components(separatedBy: "\n\n"), id: \.self) { paragraph in
                        Text(paragraph)
                            .font(.footnote)
                            .foregroundStyle(.white.opacity(0.8))
                            .frame(maxWidth: .infinity, alignment: .leading)
                    }

                    Toggle(isOn: $agreed) {
                        Text(document.declaration).font(.footnote)
                    }
                    .toggleStyle(TrackerCheckboxStyle(tint: theme.primary))
                }
            }

            VStack(spacing: 12) {
                if let problem {
                    Text(problem).font(.footnote)
                }
                Button {
                    Task { await agree() }
                } label: {
                    HStack {
                        if saving { ProgressView().tint(.white) }
                        Text(motionDenied ? "Open Settings" : "I agree")
                    }
                }
                .buttonStyle(TrackerButtonStyle())
                .disabled(!agreed || saving)

                if let onNotNow {
                    Button("Not now", action: onNotNow)
                        .font(theme.emphasisFont)
                        .foregroundStyle(.white.opacity(0.6))
                }
            }
            .padding(.bottom, 32)
        }
        .padding(.horizontal, 24)
        .foregroundStyle(.white)
        .background {
            LinearGradient(colors: theme.heroGradient, startPoint: .topLeading, endPoint: .bottomTrailing)
                .ignoresSafeArea()
        }
        .onChange(of: scenePhase) { _, phase in
            // Back from iOS Settings with Motion & Fitness on.
            if phase == .active, motionDenied, Tracker.permissions().allSatisfy({ $0.state == .granted }) {
                onDone()
            }
        }
    }

    private func agree() async {
        if motionDenied {
            openAppSettings()
            return
        }
        saving = true
        defer { saving = false }

        guard await Tracker.giveConsent(version: document.version, locale: document.locale) else {
            // Your tokenProvider returned nil: nobody is signed in.
            problem = "Couldn't record your consent. Make sure you're signed in, then try again."
            return
        }
        // Remembered across launches; records once the permission allows it.
        await Tracker.startTracking()
        if await Tracker.requestPermissions() {
            onDone()
        } else {
            motionDenied = true
            problem = "Motion & Fitness is needed to record your walking. Turn it on in Settings."
        }
    }
}

/// A square checkbox in front of its label.
struct TrackerCheckboxStyle: ToggleStyle {
    let tint: Color

    func makeBody(configuration: Configuration) -> some View {
        Button {
            configuration.isOn.toggle()
        } label: {
            HStack(alignment: .top, spacing: 12) {
                Image(systemName: configuration.isOn ? "checkmark.square.fill" : "square")
                    .font(.title3)
                    .foregroundStyle(configuration.isOn ? tint : .white.opacity(0.6))
                configuration.label
                    .multilineTextAlignment(.leading)
                    .frame(maxWidth: .infinity, alignment: .leading)
            }
        }
        .buttonStyle(.plain)
        .accessibilityAddTraits(configuration.isOn ? .isSelected : [])
    }
}
```

## 5. Notice and status capsule

`TrackerNotice` says why nothing is being recorded, with the one thing the person can do about it, and shows nothing while all is well. Put it at the top of your main screen. `TrackerStatusBadge` is a capsule for a header or toolbar.

```swift
// TrackerNotice.swift
import SwiftUI
import TrackerSDK

struct TrackerNotice: View {
    /// Show `TrackerConsentView`.
    let onGiveConsent: () -> Void

    @Environment(TrackerModel.self) private var model
    @Environment(\.trackerTheme) private var theme

    private struct Notice {
        let title: String
        let message: String
        var button: String?
        var action: () -> Void = {}
    }

    var body: some View {
        if let notice {
            VStack(alignment: .leading, spacing: 8) {
                Image(systemName: "exclamationmark.triangle")
                    .font(.system(size: 18, weight: .semibold))
                    .accessibilityHidden(true)

                VStack(alignment: .leading, spacing: 4) {
                    Text(notice.title).font(theme.emphasisFont.weight(.semibold))
                    Text(notice.message).font(theme.captionFont)
                }
                .accessibilityElement(children: .combine)

                if let button = notice.button {
                    Button(action: notice.action) {
                        Text(button)
                            .font(theme.emphasisFont.weight(.semibold))
                            .foregroundStyle(theme.alert)
                            .padding(.horizontal, 12)
                            .padding(.vertical, 6)
                            .background(.white, in: Capsule())
                    }
                    .buttonStyle(.plain)
                    .padding(.top, 4)
                }
            }
            .foregroundStyle(.white)
            .frame(maxWidth: .infinity, alignment: .leading)
            .padding(16)
            .background(theme.alert, in: RoundedRectangle(cornerRadius: theme.cardRadius))
        }
    }

    private var notice: Notice? {
        switch model.status?.state {
        case .needsConsent:
            return Notice(title: "Movement tracking is off",
                          message: "Give your consent to start recording your walking.",
                          button: "Give consent", action: onGiveConsent)
        case .withdrawn:
            return Notice(title: "Movement tracking is paused",
                          message: "You withdrew your consent. Movement is not recorded until you give it again.",
                          button: "Give consent again", action: onGiveConsent)
        case .needsPermissions:
            if model.permissions.contains(where: { $0.state == .notDetermined }) {
                return Notice(title: "Movement tracking is paused",
                              message: "Allow Motion & Fitness so your walking can be recorded.",
                              button: "Allow", action: { Task { await Tracker.requestPermissions() } })
            }
            return Notice(title: "Movement tracking is paused",
                          message: "Motion & Fitness is off for this app, so walking isn't recorded. Turn it on in Settings.",
                          button: "Open Settings", action: openAppSettings)
        case .stopped:
            return Notice(title: "Movement tracking is off",
                          message: "Background tracking is turned off, so walking isn't recorded.",
                          button: "Turn on", action: { Task { await Tracker.startTracking() } })
        case .studyInactive:
            return Notice(title: "The study isn't active at the moment",
                          message: "Walking isn't recorded until it resumes. There's nothing you need to do.")
        case .revoked:
            return Notice(title: "You're no longer taking part",
                          message: "Your walking isn't recorded any more.")
        case .signedOut:
            return Notice(title: "You're signed out",
                          message: "Sign in to record your walking.")
        default:
            return nil
        }
    }
}

/// What is recording right now, as a capsule.
struct TrackerStatusBadge: View {
    @Environment(TrackerModel.self) private var model
    @Environment(\.trackerTheme) private var theme

    var body: some View {
        let label = self.label
        TrackerCapsule(text: label.text, color: label.color)
    }

    private var label: (text: String, color: Color) {
        guard let status = model.status else { return ("…", theme.secondaryText) }
        if status.recording.walkTest { return ("Walk test", theme.action) }
        if status.recording.manual { return ("Recording a walk", theme.action) }
        switch status.state {
        case .active: return ("Tracking walks", theme.primary)
        case .stopped: return ("Tracking off", theme.secondaryText)
        case .signedOut, .notConfigured: return ("Signed out", theme.secondaryText)
        default: return ("Paused", theme.error)
        }
    }
}
```

## 6. Today's activity and this week

`RecordedTodayCard` shows today's recorded walking, split into background tracking and recorded walks or walk tests. `RecordWalkCard` leads to the walk screen. `RecordedWeekCard` shows the last seven days, with today highlighted. It needs nothing but the SDK; `WalkingWeekCard` ([Walking this week](#14-walking-this-week)) is the same card with Kinetikos' walking time.

![The Today screen, in light and dark mode](../images/templates/today.png)

```swift
// TodayCards.swift
import SwiftUI
import TrackerSDK

struct RecordedTodayCard: View {
    @Environment(TrackerModel.self) private var model
    @Environment(\.trackerTheme) private var theme

    var body: some View {
        let today = model.recordedDays.last
        let total = minutes(today?.totalSeconds ?? 0)
        let active = minutes(today?.activeSeconds ?? 0)

        VStack(alignment: .leading, spacing: 16) {
            Text("Recorded Time").font(theme.titleFont)

            HStack(alignment: .firstTextBaseline, spacing: 4) {
                Text("\(total)").font(theme.numberFont)
                Text("min").font(theme.titleFont).foregroundStyle(theme.secondaryText)
            }

            SplitBar(passive: today?.passiveSeconds ?? 0, active: today?.activeSeconds ?? 0)
                .frame(height: 8)

            HStack(spacing: 16) {
                legend(theme.passive, "\(max(0, total - active)) min passive")
                legend(theme.primary, "\(active) min active")
            }
        }
        .foregroundStyle(theme.text)
        .trackerCard()
    }

    private func legend(_ color: Color, _ text: String) -> some View {
        HStack(spacing: 4) {
            Circle().fill(color).frame(width: 8, height: 8)
            Text(text).font(theme.captionFont).foregroundStyle(theme.secondaryText)
        }
    }
}

/// Background and active time side by side, in proportion.
private struct SplitBar: View {
    let passive: Int
    let active: Int
    @Environment(\.trackerTheme) private var theme

    var body: some View {
        GeometryReader { geo in
            let total = CGFloat(max(passive + active, 1))
            ZStack(alignment: .leading) {
                Capsule().fill(theme.separator.opacity(0.4))
                HStack(spacing: passive > 0 && active > 0 ? 2 : 0) {
                    if passive > 0 {
                        Capsule().fill(theme.passive)
                            .frame(width: max(geo.size.width * CGFloat(passive) / total - 1, 0))
                    }
                    if active > 0 {
                        Capsule().fill(theme.primary)
                            .frame(width: max(geo.size.width * CGFloat(active) / total - 1, 0))
                    }
                }
            }
        }
    }
}

struct RecordWalkCard: View {
    let onStartWalking: () -> Void
    @Environment(\.trackerTheme) private var theme

    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            Text("Record a walk").font(theme.titleFont)
            Text("Higher-quality movement data than background tracking.")
                .font(theme.bodyFont)
                .foregroundStyle(theme.secondaryText)
            Button(action: onStartWalking) {
                Label("Start walking", systemImage: "figure.walk")
            }
            .buttonStyle(TrackerButtonStyle())
            .padding(.top, 4)
        }
        .foregroundStyle(theme.text)
        .trackerCard()
    }
}

struct RecordedWeekCard: View {
    @Environment(TrackerModel.self) private var model
    @Environment(\.trackerTheme) private var theme

    private let plotHeight: CGFloat = 72

    var body: some View {
        let days = model.recordedDays
        let longest = CGFloat(max(days.map(\.totalSeconds).max() ?? 0, 1))
        let average = days.isEmpty ? 0 : minutes(days.map(\.totalSeconds).reduce(0, +) / days.count)

        VStack(alignment: .leading, spacing: 16) {
            HStack {
                Text("This week").font(theme.titleFont)
                Spacer()
                Text("avg \(average) min").font(theme.captionFont).foregroundStyle(theme.secondaryText)
            }

            HStack(alignment: .bottom, spacing: 8) {
                ForEach(days, id: \.day) { day in
                    let isToday = Calendar.current.isDateInToday(day.day)
                    VStack(spacing: 4) {
                        Spacer(minLength: 0)
                        RoundedRectangle(cornerRadius: 4)
                            .fill(isToday ? AnyShapeStyle(theme.primary.gradient) : AnyShapeStyle(theme.primary.opacity(0.25)))
                            .frame(height: max(2, plotHeight * CGFloat(day.totalSeconds) / longest))
                        Text(day.day.formatted(.dateTime.weekday(.narrow)))
                            .font(.system(size: 12, weight: .semibold))
                            .foregroundStyle(theme.secondaryText)
                            .frame(height: 18)
                    }
                    .frame(maxWidth: .infinity)
                    .accessibilityElement(children: .ignore)
                    .accessibilityLabel("\(day.day.formatted(.dateTime.weekday(.wide))), \(minutes(day.totalSeconds)) minutes")
                }
            }
            .frame(height: plotHeight + 22)
        }
        .foregroundStyle(theme.text)
        .trackerCard()
    }
}

private func minutes(_ seconds: Int) -> Int {
    Int((Double(seconds) / 60).rounded())
}
```

## 7. Walk screen

A switch between the 6-minute walk test and a free walk, a ring that counts down the test (or up, for a free walk), and one start/stop button. Stopping a test early asks first, because the test is then discarded. After a test, the screen says how it ended. Coming back to the screen mid-walk shows the session that is running.

![The walk screen, in light and dark mode](../images/templates/walk.png)

```swift
// WalkSessionView.swift
import SwiftUI
import TrackerSDK

struct WalkSessionView: View {
    /// Lock the test, e.g. until About You is complete. The button still
    /// works and calls `onLockedTap`, so the person finds out why.
    var walkTestLocked = false
    var onLockedTap: () -> Void = {}

    @Environment(TrackerModel.self) private var model
    @Environment(\.trackerTheme) private var theme
    @State private var testMode = true
    @State private var confirmStop = false
    @State private var couldNotStart = false

    private var recording: TrackerStatus.Recording? { model.status?.recording }
    private var running: Bool { recording.map { $0.manual || $0.walkTest } ?? false }
    private var runningTest: Bool { recording?.walkTest ?? false }

    var body: some View {
        ScrollView {
            VStack(spacing: 24) {
                ModeSwitch(testMode: $testMode)
                    .disabled(running)

                TimelineView(.periodic(from: .now, by: 1)) { context in
                    ring(at: context.date)
                }

                statusArea
                sessionButton

                Text(testMode
                     ? "Walk at your normal pace until the timer ends. The test must be continuous, without pauses or stops. Failing to do so can make the result invalid."
                     : "Walk for up to 1 hour. Your session will be saved when you press the stop button.")
                    .font(theme.bodyFont)
                    .foregroundStyle(theme.secondaryText)
                    .multilineTextAlignment(.center)

                if testMode && !running && walkTestLocked {
                    Text("Locked until you fill in About You.")
                        .font(theme.captionFont)
                        .foregroundStyle(theme.error)
                }
                if !model.motionGranted {
                    Label("Motion & Fitness permission required", systemImage: "exclamationmark.triangle.fill")
                        .font(theme.captionFont)
                        .foregroundStyle(theme.warning)
                }
            }
            .padding(16)
            .frame(maxWidth: .infinity)
        }
        .background(theme.screenBackground)
        .onAppear(perform: showRunningSession)
        .onChange(of: running) { showRunningSession() }
        .onChange(of: runningTest) { showRunningSession() }
        .alert("Stop the test?", isPresented: $confirmStop) {
            Button("Stop test", role: .destructive) { Task { await Tracker.stopWalkTest() } }
            Button("Keep walking", role: .cancel) {}
        } message: {
            Text("The six minutes are not up yet. Stopping now discards this recording: nothing is saved.")
        }
        .alert("Couldn't start", isPresented: $couldNotStart) {
            Button("OK", role: .cancel) {}
        } message: {
            Text("Check that you've given your consent and that Motion & Fitness is on.")
        }
    }

    // MARK: Ring

    private func ring(at now: Date) -> some View {
        let duration = Tracker.walkTestDurationSeconds
        let elapsed = recording?.sessionStartedAt.map { max(0, Int(now.timeIntervalSince($0))) } ?? 0
        let remaining = max(0, duration - elapsed)
        let completed = !running && testMode && model.walkTestOutcome == .completed

        let seconds: Int
        if running {
            seconds = runningTest ? remaining : elapsed
        } else {
            seconds = testMode && !completed ? duration : 0
        }
        let progress = running && runningTest ? Double(remaining) / Double(duration) : 1

        return CountdownRing(
            progress: progress,
            color: running ? theme.action : theme.primary,
            halo: completed,
            animated: running
        ) {
            TimerText(seconds: seconds)
        }
    }

    // MARK: Status

    private var statusArea: some View {
        ZStack {
            // Holds the height, so the ring doesn't move when a status appears.
            TrackerCapsule(text: "Recording", color: theme.primary).hidden()

            if running {
                TrackerCapsule(text: runningTest ? "6-Minute Walk Test" : "Recording", color: theme.primary)
            } else if testMode, let outcome = model.walkTestOutcome {
                if outcome == .completed {
                    VStack(spacing: 8) {
                        TrackerCapsule(text: "Finished 6-Minute Walk", color: theme.primary)
                        Text("Your result appears a few minutes after the recording is uploaded.")
                            .font(theme.captionFont)
                            .foregroundStyle(theme.secondaryText)
                            .multilineTextAlignment(.center)
                    }
                } else {
                    Text(Self.discarded(outcome))
                        .font(theme.emphasisFont)
                        .foregroundStyle(theme.error)
                        .multilineTextAlignment(.center)
                }
            }
        }
    }

    private static func discarded(_ outcome: TrackerStatus.WalkTestOutcome) -> String {
        switch outcome {
        case .stoppedEarly: return "Test stopped before six minutes. It was not saved."
        default: return "Test stopped because of an error. It was not saved."
        }
    }

    // MARK: Button

    private var sessionButton: some View {
        let label = running
            ? (runningTest ? "Stop test" : "Stop walk")
            : (testMode ? "Start test" : "Start walk")
        return Button(action: startOrStop) {
            Label(label, systemImage: running ? "stop.fill" : "play.fill")
                .font(theme.buttonFont)
                .foregroundStyle(.white)
                .padding(.horizontal, 32)
                .padding(.vertical, 16)
                .background(running ? theme.error : theme.primary, in: Capsule())
                .shadow(color: .black.opacity(0.1), radius: 4, y: 1)
        }
        .buttonStyle(.plain)
    }

    private func startOrStop() {
        if running {
            if runningTest {
                confirmStop = true
            } else {
                Task { await Tracker.stopManualRecording() }
            }
        } else if testMode && walkTestLocked {
            onLockedTap()
        } else {
            Task {
                let started: Bool
                if testMode {
                    started = await model.startWalkTest()
                } else {
                    started = await model.startManualRecording()
                }
                couldNotStart = !started
            }
        }
    }

    /// The session already running decides the mode.
    private func showRunningSession() {
        if running { testMode = runningTest }
    }
}

private struct ModeSwitch: View {
    @Binding var testMode: Bool
    @Environment(\.trackerTheme) private var theme
    @Environment(\.isEnabled) private var isEnabled

    var body: some View {
        HStack(spacing: 4) {
            segment("6-minute test", selected: testMode) { testMode = true }
            segment("Free walk", selected: !testMode) { testMode = false }
        }
        .padding(4)
        .background(theme.cardBackground, in: RoundedRectangle(cornerRadius: theme.controlRadius))
        .overlay {
            RoundedRectangle(cornerRadius: theme.controlRadius).stroke(theme.separator, lineWidth: 1)
        }
    }

    private func segment(_ title: String, selected: Bool, action: @escaping () -> Void) -> some View {
        Button(action: action) {
            Text(title)
                .font(.system(size: 16, weight: selected ? .semibold : .regular))
                .foregroundStyle(selected ? .white : theme.secondaryText)
                .opacity(isEnabled ? 1 : 0.5)
                .frame(maxWidth: .infinity)
                .padding(.vertical, 12)
                .background(selected ? theme.primary : .clear, in: RoundedRectangle(cornerRadius: theme.controlRadius - 4))
                .contentShape(Rectangle())
        }
        .buttonStyle(.plain)
        .accessibilityAddTraits(selected ? .isSelected : [])
    }
}

/// Drains counter-clockwise from twelve o'clock as the test runs. A completed
/// test gains a halo, which tells it apart from the full ring at rest.
private struct CountdownRing<Content: View>: View {
    let progress: Double
    let color: Color
    let halo: Bool
    let animated: Bool
    @ViewBuilder let content: () -> Content

    @Environment(\.trackerTheme) private var theme
    private let size: CGFloat = 220
    private let stroke: CGFloat = 10

    var body: some View {
        ZStack {
            if halo {
                Circle().stroke(color.opacity(0.25), lineWidth: stroke * 2.4).padding(stroke / 2)
            }
            Circle().stroke(theme.separator, lineWidth: stroke).padding(stroke / 2)
            Circle()
                .trim(from: 0, to: progress)
                .stroke(color, style: StrokeStyle(lineWidth: stroke, lineCap: .round))
                .rotationEffect(.degrees(-90))
                .scaleEffect(x: -1, y: 1)
                .padding(stroke / 2)
                .animation(animated ? .linear(duration: 1) : nil, value: progress)
            content()
        }
        .frame(width: size, height: size)
    }
}

private struct TimerText: View {
    let seconds: Int
    @Environment(\.trackerTheme) private var theme

    var body: some View {
        let hours = seconds / 3600
        let minutes = seconds % 3600 / 60
        let secs = seconds % 60
        Text(hours > 0
             ? String(format: "%02d:%02d:%02d", hours, minutes, secs)
             : String(format: "%02d:%02d", minutes, secs))
            .font(theme.timerFont)
            .monospacedDigit()
            .lineLimit(1)
            .minimumScaleFactor(0.7)
            .foregroundStyle(theme.text)
    }
}
```

## 8. Settings

Four `Section`s for a settings `List`: cloud sync, permissions, consent and sign-out, and a diagnostics report for your support team.

![The Settings sections, in light and dark mode](../images/templates/settings.png)

```swift
// SettingsSections.swift
import SwiftUI
import TrackerSDK

struct CloudSyncSection: View {
    @Environment(TrackerModel.self) private var model
    @Environment(\.trackerTheme) private var theme
    @State private var syncing = false

    var body: some View {
        @Bindable var model = model
        Section {
            HStack {
                Label("Cloud Sync", systemImage: "icloud.fill")
                Spacer()
                Circle().fill(state.color).frame(width: 8, height: 8)
                Text(state.text).foregroundStyle(.secondary)
            }

            Toggle(isOn: $model.allowCellular) {
                Label("Use Cellular Data", systemImage: "antenna.radiowaves.left.and.right")
            }
            .tint(theme.primary)

            Button {
                Task {
                    syncing = true
                    await Tracker.syncNow()
                    syncing = false
                }
            } label: {
                HStack {
                    Spacer()
                    if syncing {
                        ProgressView()
                        Text("Syncing…")
                    } else {
                        Label("Sync Now", systemImage: "arrow.triangle.2.circlepath")
                    }
                    Spacer()
                }
            }
            .disabled(syncing)
        } header: {
            Text("Cloud Sync").foregroundStyle(theme.sectionTitle)
        } footer: {
            Text(footer).foregroundStyle(theme.sectionTitle)
        }
        .listRowBackground(theme.cardBackground)
    }

    private var state: (text: String, color: Color) {
        guard let sync = model.status?.sync else { return ("…", theme.secondaryText) }
        if sync.pendingCount == 0 { return ("Up to date", theme.primary) }
        if syncing || sync.uploadingCount > 0 { return ("Uploading \(sync.pendingCount)…", theme.primary) }
        switch sync.waitingFor {
        case .network?: return ("Offline", theme.secondaryText)
        case .wifi?: return ("Waiting for Wi-Fi", theme.warning)
        case .lowDataMode?: return ("Low Data Mode is on", theme.warning)
        case nil: return ("\(sync.pendingCount) pending", theme.warning)
        default: return ("Checking consent", theme.warning)
        }
    }

    private var footer: String {
        var text = model.allowCellular
            ? "Recordings upload automatically over any network."
            : "Recordings upload automatically on Wi-Fi."
        if let last = model.status?.sync.lastSyncedAt {
            text += " Last upload \(last.formatted(.relative(presentation: .named)))."
        }
        return text
    }
}

struct TrackerPermissionsSection: View {
    @Environment(TrackerModel.self) private var model
    @Environment(\.trackerTheme) private var theme

    private var motion: TrackerPermission.State? {
        model.permissions.first { $0.kind == .motion }?.state
    }

    var body: some View {
        Section {
            HStack {
                Label("Motion & Fitness", systemImage: "figure.walk.motion")
                Spacer()
                Text(motionText)
                    .font(theme.emphasisFont)
                    .foregroundStyle(motion == .granted ? theme.primary : motion == .denied ? theme.error : .secondary)
            }
            if motion == .notDetermined {
                Button("Allow Motion & Fitness") {
                    Task { await Tracker.requestPermissions() }
                }
            } else if motion == .denied {
                Button("Open Settings", action: openAppSettings)
            }
            if let backgroundNote {
                Label(backgroundNote, systemImage: "exclamationmark.triangle")
                    .font(theme.captionFont)
                    .foregroundStyle(theme.warning)
            }
        } header: {
            VStack(alignment: .leading, spacing: 8) {
                Text("Permissions")
                Text("Change these permissions to stop and resume data capture at any time.")
                    .font(theme.captionFont)
                    .textCase(nil)
            }
            .foregroundStyle(theme.sectionTitle)
        }
        .listRowBackground(theme.cardBackground)
    }

    private var motionText: String {
        switch motion {
        case .granted?: return "Allowed"
        case .denied?: return "Not allowed"
        default: return "Not asked"
        }
    }

    /// Not required, but without it walks are collected only when the app opens.
    private var backgroundNote: String? {
        switch model.status?.backgroundRefresh {
        case .off?: return "Background App Refresh is off: walks are collected when you open the app."
        case .restricted?: return "Low Power Mode limits background work: walks are collected when you open the app."
        default: return nil
        }
    }
}

struct ParticipationSection: View {
    /// Show `TrackerConsentView`.
    let onGiveConsent: () -> Void
    /// Your own sign-out. `Tracker.signOut()` runs first, so a last upload can
    /// still get a token.
    let onSignOut: () async -> Void

    @Environment(TrackerModel.self) private var model
    @Environment(\.trackerTheme) private var theme
    @State private var confirmWithdraw = false
    @State private var confirmSignOut = false

    var body: some View {
        Section {
            if model.status?.state == .needsConsent || model.status?.state == .withdrawn {
                Button("Give consent", action: onGiveConsent)
            } else {
                Button("Withdraw consent", role: .destructive) { confirmWithdraw = true }
            }
            Button("Sign out", role: .destructive) { confirmSignOut = true }
        } header: {
            Text("Study").foregroundStyle(theme.sectionTitle)
        } footer: {
            Text("Withdrawing stops recording at once. You can give your consent again later.")
                .foregroundStyle(theme.sectionTitle)
        }
        .listRowBackground(theme.cardBackground)
        .alert("Withdraw consent?", isPresented: $confirmWithdraw) {
            Button("Withdraw", role: .destructive) { Task { await Tracker.withdrawConsent() } }
            Button("Cancel", role: .cancel) {}
        } message: {
            Text("Your walking stops being recorded, and anything recorded from now on is deleted without being sent.")
        }
        .alert("Sign out?", isPresented: $confirmSignOut) {
            Button("Sign out", role: .destructive) {
                Task {
                    await Tracker.signOut()
                    await onSignOut()
                }
            }
            Button("Cancel", role: .cancel) {}
        }
    }
}

/// A plain-text report of what the SDK is doing on this phone, for a support
/// ticket. It holds no tokens, no ids of yours and no sensor data.
struct TrackerSupportSection: View {
    @Environment(\.trackerTheme) private var theme
    @State private var report: String?

    var body: some View {
        Section {
            if let report {
                ShareLink(item: report) {
                    Label("Share diagnostics", systemImage: "square.and.arrow.up")
                }
            } else {
                ProgressView()
            }
            LabeledContent("Tracker SDK", value: Tracker.sdkVersion)
        } header: {
            Text("Support").foregroundStyle(theme.sectionTitle)
        }
        .listRowBackground(theme.cardBackground)
        .task { report = await Tracker.diagnostics().description }
    }
}
```

## 9. The Kinetikos API

What Kinetikos makes of the recordings, the SDK doesn't return: your app reads it from Kinetikos directly, with the same participant token the SDK uses (your [`tokenProvider`](using-the-sdk.md#the-token-provider)):

| Endpoint | What |
|---|---|
| `GET /v1/walk-tests?limit=20&offset=0` | The participant's 6-minute walk-test results, `{ "tests": [ … ] }` |
| `GET /v1/profile/demographics` | About You: date of birth, gender at birth, height, weight |
| `PUT /v1/profile/demographics` | Change any of them; a field sent as `null` is cleared, one left out is kept |
| `GET /v1/viz?tz=Europe/Lisbon` | Gait Vitals for yesterday, and the usual walking pattern by hour and by weekday |
| `GET /v1/stats/minutes/daily?tz=Europe/Lisbon` | The last seven days, today last: minutes recorded, and how much of them was walking |

Send the phone's own time zone as `tz`: it decides which day is yesterday, and which day each recording falls in. `KinetikosAPI` does.

**Walk-test results.** A completed test's row appears once its recording is uploaded, usually within minutes. Kinetikos may refine its figures later. `step_distance` is the distance walked in metres, `velocity` the average speed in m/s, and `mets` the effort in METs. `notes` is empty for a clean test. Otherwise it flags a problem: `INVALID` means don't show the figures; `NO_DATA` means nothing usable, so leave the row out; anything else (`CHECK`, `short_test`, …) means the result is doubtful and the person should repeat the test.

**About You.** Kinetikos uses date of birth, gender at birth, height and weight to work out walk-test effort, and uses population averages for what is missing. The backend accepts `gender_at_birth` as `male`, `female`, `intersex` or `prefer_not_to_say`, height from 50 to 260 cm, weight from 10 to 400 kg, and a date of birth in the past, as `yyyy-MM-dd`. The tracKer app asks for all four before the walk test; whether you do is up to you.

**Gait Vitals.** Each night Kinetikos compares the day's walking with the person's usual range: the median and spread of up to the previous 90 days. `gait_vitals.vitals` has one point per metric with enough history: the day's `value`, the usual `med`, and `z`, how far from usual (clamped to ±3). `status` is `typical` within one spread of usual, `mild` up to two, and `outlier` beyond. `summary` counts them. With no walking that day, `vitals` is empty and `summary` null. `daily_pattern` and `weekly_pattern` hold the usual value of each metric for each hour of the day (24, midnight first) and each day of the week (7, Monday first); `null` where there's no walking to go by. The metrics are duration (sent in seconds; `GaitMetric.formatted` shows minutes), steps, distance (metres), speed (m/s) and vigour (MET-minutes, shown as Effort).

**Walking time.** Every day of the window is there, with zeros for a day with nothing recorded. `total_minutes` is everything recorded: background tracking, recorded walks and walk tests. `processed` is what Kinetikos found in the day's background tracking: `walking_minutes`, and a `status` of `processed` (all analysed), `partial` (some; the figure can grow), `pending` (uploaded, none analysed yet: `walking_minutes` is `null`), `no_data` (nothing recorded) or `failed` (some recordings couldn't be analysed). It's missing while Kinetikos has no analysis for the participant yet; show recorded time then.

```swift
// KinetikosAPI.swift
import Foundation

enum KinetikosAPI {
    /// The same environment as `Tracker.configure`.
    static let host = URL(string: "https://tracker-api.kinetikos.io")!

    static func walkTests(limit: Int = 20) async throws -> [WalkTestResult] {
        let page: WalkTestPage = try await send("GET", "v1/walk-tests", query: [URLQueryItem(name: "limit", value: "\(limit)")])
        return page.tests
    }

    static func demographics() async throws -> Demographics {
        try await send("GET", "v1/profile/demographics")
    }

    static func saveDemographics(_ demographics: Demographics) async throws -> Demographics {
        let encoder = JSONEncoder()
        encoder.keyEncodingStrategy = .convertToSnakeCase
        return try await send("PUT", "v1/profile/demographics", body: encoder.encode(demographics))
    }

    /// Gait Vitals for yesterday in `timeZone`, and the usual walking pattern.
    static func gaitVitals(timeZone: TimeZone = .current) async throws -> GaitVitalsReport {
        try await send("GET", "v1/viz", query: [URLQueryItem(name: "tz", value: timeZone.identifier)])
    }

    /// The last seven days in `timeZone`, today last.
    static func walkingWeek(timeZone: TimeZone = .current) async throws -> WalkingWeek {
        try await send("GET", "v1/stats/minutes/daily", query: [URLQueryItem(name: "tz", value: timeZone.identifier)])
    }

    private static func send<T: Decodable>(
        _ method: String, _ path: String, query: [URLQueryItem] = [], body: Data? = nil
    ) async throws -> T {
        var url = host.appending(path: path)
        if !query.isEmpty { url.append(queryItems: query) }
        var request = URLRequest(url: url)
        request.httpMethod = method
        if let body {
            request.httpBody = body
            request.setValue("application/json", forHTTPHeaderField: "Content-Type")
        }
        // A refused token (401, e.g. expired) is retried once with a new one, as the SDK does.
        for forceRefresh in [false, true] {
            guard let token = try await ParticipantTokens.fetch(forceRefresh: forceRefresh) else {
                throw KinetikosAPIError.signedOut
            }
            request.setValue("Bearer \(token)", forHTTPHeaderField: "Authorization")
            let (data, response) = try await URLSession.shared.data(for: request)
            let status = (response as? HTTPURLResponse)?.statusCode ?? 0
            if status == 401 && !forceRefresh { continue }
            guard (200..<300).contains(status) else { throw KinetikosAPIError.status(status) }
            let decoder = JSONDecoder()
            decoder.keyDecodingStrategy = .convertFromSnakeCase
            return try decoder.decode(T.self, from: data)
        }
        throw KinetikosAPIError.status(401)
    }
}

enum KinetikosAPIError: Error {
    /// Your tokenProvider returned nil.
    case signedOut
    case status(Int)
}

/// One 6-minute walk test, as Kinetikos measured it.
struct WalkTestResult: Decodable, Identifiable, Sendable {
    let id: String
    /// The day of the test in the phone's time zone, "yyyy-MM-dd".
    let dateRef: String?
    /// Metres walked.
    let stepDistance: Double?
    /// Average speed, m/s.
    let velocity: Double?
    /// Effort, in METs.
    let mets: Double?
    /// Empty for a clean test.
    let notes: String?

    enum Flag { case invalid, noData, doubtful }

    var flag: Flag? {
        switch notes?.trimmingCharacters(in: .whitespacesAndNewlines).uppercased() {
        case nil, "": return nil
        case "INVALID": return .invalid
        case "NO_DATA": return .noData
        default: return .doubtful
        }
    }

    var day: Date? { dateRef.flatMap(kinetikosDay) }
}

struct WalkTestPage: Decodable, Sendable {
    let tests: [WalkTestResult]
}

/// About You. A field left nil isn't sent, so it isn't changed.
struct Demographics: Codable, Sendable, Equatable {
    /// "yyyy-MM-dd".
    var dateOfBirth: String?
    /// male, female, intersex or prefer_not_to_say.
    var genderAtBirth: String?
    var heightCm: Double?
    var weightKg: Double?

    var isComplete: Bool {
        dateOfBirth != nil && genderAtBirth != nil && heightCm != nil && weightKg != nil
    }
}

/// What Gait Vitals measure, by the names Kinetikos sends.
enum GaitMetric: String, Decodable, CaseIterable, Identifiable, Sendable {
    case duration, steps, distance, speed, vigour

    var id: Self { self }

    var title: String {
        switch self {
        case .duration: "Duration"
        case .steps: "Steps"
        case .distance: "Distance"
        case .speed: "Speed"
        case .vigour: "Effort"
        }
    }

    var unit: String {
        switch self {
        case .duration: "min"
        case .steps: "steps"
        case .distance: "m"
        case .speed: "m/s"
        case .vigour: "MET-min"
        }
    }

    /// An SF Symbol.
    var symbol: String {
        switch self {
        case .duration: "clock.fill"
        case .steps: "figure.walk"
        case .distance: "point.topleft.down.to.point.bottomright.curvepath.fill"
        case .speed: "gauge.with.dots.needle.67percent"
        case .vigour: "flame.fill"
        }
    }

    /// A value as Kinetikos sends it, as the cards print it, without the unit.
    /// Kinetikos sends duration in seconds; it's printed in minutes.
    func formatted(_ value: Double) -> String {
        switch self {
        case .speed: value.formatted(.number.precision(.fractionLength(2)))
        case .vigour: value.formatted(.number.precision(.fractionLength(1)))
        case .duration: (value / 60).formatted(.number.precision(.fractionLength(0)))
        case .steps, .distance: value.formatted(.number.precision(.fractionLength(0)))
        }
    }
}

/// Gait Vitals and the usual walking pattern.
struct GaitVitalsReport: Decodable, Sendable {
    /// The day the vitals describe: yesterday, "yyyy-MM-dd".
    let date: String
    let gaitVitals: GaitVitals
    /// The usual value in each hour of the day, midnight first.
    let dailyPattern: MetricSlots
    /// The usual value on each day of the week, Monday first.
    let weeklyPattern: MetricSlots

    var day: Date? { kinetikosDay(date) }

    /// Whether either pattern has anything to show.
    var hasPattern: Bool {
        GaitMetric.allCases.contains { dailyPattern.hasData($0) || weeklyPattern.hasData($0) }
    }
}

struct GaitVitals: Decodable, Sendable {
    /// One point per metric with enough history; empty with no walking that day.
    let vitals: [Vital]
    /// Nil when `vitals` is empty.
    let summary: Summary?

    struct Vital: Decodable, Identifiable, Sendable {
        let metric: GaitMetric
        /// The day's value, in the metric's unit.
        let value: Double
        /// The usual value.
        let med: Double
        /// How far from usual, from -3 to 3.
        let z: Double
        /// typical, mild or outlier.
        let status: String?

        var id: GaitMetric { metric }

        /// Kinetikos' verdict; worked out from `z` only if it sent none.
        var level: Level {
            switch status {
            case "typical": .typical
            case "mild": .mild
            case "outlier": .outlier
            default: abs(z) < 1 ? .typical : abs(z) < 2 ? .mild : .outlier
            }
        }
    }

    enum Level: Sendable {
        case typical, mild, outlier
    }

    struct Summary: Decodable, Sendable {
        /// Metrics that aren't outliers, out of `total`.
        let within: Int
        let total: Int
        /// The outliers above and below the usual range.
        let above: [GaitMetric]
        let below: [GaitMetric]
    }
}

/// One value per slot for each metric; nil where there's nothing to go by.
struct MetricSlots: Decodable, Sendable {
    let duration: [Double?]
    let steps: [Double?]
    let distance: [Double?]
    let speed: [Double?]
    let vigour: [Double?]

    subscript(metric: GaitMetric) -> [Double?] {
        switch metric {
        case .duration: duration
        case .steps: steps
        case .distance: distance
        case .speed: speed
        case .vigour: vigour
        }
    }

    func hasData(_ metric: GaitMetric) -> Bool {
        self[metric].contains { ($0 ?? 0) > 0 }
    }
}

/// The last seven days, oldest first.
struct WalkingWeek: Decodable, Sendable {
    let days: [Day]

    /// Whether Kinetikos sent walking time. Without it, show recorded time.
    var hasWalkingTime: Bool { days.contains { $0.processed != nil } }

    struct Day: Decodable, Sendable {
        /// "yyyy-MM-dd" in the time zone asked for.
        let date: String
        /// Everything recorded: background tracking, recorded walks and walk tests.
        let totalMinutes: Double
        /// What Kinetikos found in the day's background tracking.
        let processed: Processed?
    }

    struct Processed: Decodable, Sendable {
        let status: Analysis
        /// The walking found so far; nil while none of the day is analysed.
        let walkingMinutes: Double?
    }

    enum Analysis: String, Decodable, Sendable {
        case processed, partial, pending, failed
        case noData = "no_data"

        /// The figure won't change any more.
        var isSettled: Bool { self == .processed || self == .noData }
    }
}

/// A Kinetikos day, "yyyy-MM-dd", as a date on this phone. Kinetikos counts days
/// on the Gregorian calendar, whichever calendar the phone shows.
func kinetikosDay(_ text: String) -> Date? {
    let parts = text.split(separator: "-").compactMap { Int($0) }
    guard parts.count == 3 else { return nil }
    return gregorian.date(from: DateComponents(year: parts[0], month: parts[1], day: parts[2]))
}

/// The other way round.
func kinetikosDayString(_ date: Date) -> String {
    let day = gregorian.dateComponents([.year, .month, .day], from: date)
    return String(format: "%04d-%02d-%02d", day.year ?? 0, day.month ?? 0, day.day ?? 0)
}

private var gregorian: Calendar {
    var calendar = Calendar(identifier: .gregorian)
    calendar.timeZone = .current
    return calendar
}
```

## 10. Walk-test results card

The latest results, as in the tracKer app's Stats tab. A flagged test shows a mark instead of its number; tapping it says what's wrong. The card reloads after each upload.

![The walk-test results card, in light and dark mode](../images/templates/walk-test-results.png)

```swift
// WalkTestResultsCard.swift
import SwiftUI
import TrackerSDK

struct WalkTestResultsCard: View {
    var limit = 5

    @Environment(TrackerModel.self) private var model
    @Environment(\.trackerTheme) private var theme
    @State private var tests: [WalkTestResult]?
    @State private var failed = false
    @State private var explaining: WalkTestResult?

    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            Text("6-Minute Walk Test").font(theme.titleFont)

            if let tests, tests.isEmpty {
                Text("No results yet. A completed test shows here a few minutes after it's uploaded.")
                    .font(theme.bodyFont)
                    .foregroundStyle(theme.secondaryText)
            } else if let tests {
                header
                ForEach(Array(tests.prefix(limit).enumerated()), id: \.element.id) { index, test in
                    row(number: index + 1, test)
                }
            } else if failed {
                Text("Couldn't load your results.")
                    .font(theme.bodyFont)
                    .foregroundStyle(theme.secondaryText)
            } else {
                ProgressView().frame(maxWidth: .infinity)
            }
        }
        .foregroundStyle(theme.text)
        .trackerCard()
        .task(id: model.status?.sync.lastSyncedAt) { await load() }
        .alert(
            explaining?.flag == .invalid ? "Invalid test" : "Anomalies found",
            isPresented: Binding(get: { explaining != nil }, set: { if !$0 { explaining = nil } }),
            presenting: explaining
        ) { _ in
            Button("OK", role: .cancel) {}
        } message: { test in
            Text(test.flag == .invalid
                 ? "This test was considered invalid. Please repeat the test."
                 : "Some anomalies were found while processing this test. We recommend repeating the test to make sure the results are valid.")
        }
    }

    private func load() async {
        do {
            tests = try await KinetikosAPI.walkTests().filter { $0.flag != .noData }
            failed = false
        } catch {
            failed = tests == nil
        }
    }

    private var header: some View {
        HStack(spacing: 8) {
            Spacer().frame(width: 16)
            Text("Date").frame(maxWidth: .infinity, alignment: .leading)
            Text("Distance").frame(width: 62, alignment: .trailing)
            Text("Speed").frame(width: 72, alignment: .trailing)
            Text("Vigour").frame(width: 48, alignment: .trailing)
        }
        .font(theme.captionFont)
        .foregroundStyle(theme.secondaryText)
    }

    private func row(number: Int, _ test: WalkTestResult) -> some View {
        let invalid = test.flag == .invalid
        return HStack(spacing: 8) {
            Group {
                switch test.flag {
                case .invalid?:
                    Image(systemName: "exclamationmark.circle.fill").foregroundStyle(theme.error)
                case .doubtful?:
                    Image(systemName: "exclamationmark.triangle.fill").foregroundStyle(theme.warning)
                default:
                    Text("\(number)").foregroundStyle(theme.secondaryText)
                }
            }
            .font(theme.captionFont)
            .frame(width: 16)

            Text(test.day?.formatted(.dateTime.day().month(.abbreviated)) ?? test.dateRef ?? "—")
                .frame(maxWidth: .infinity, alignment: .leading)
            Text(invalid ? "-" : test.stepDistance.map { "\(Int($0.rounded())) m" } ?? "—")
                .foregroundStyle(theme.primary)
                .frame(width: 62, alignment: .trailing)
            Text(invalid ? "-" : test.velocity.map { String(format: "%.2f m/s", $0) } ?? "—")
                .frame(width: 72, alignment: .trailing)
            Text(invalid ? "-" : test.mets.map { String(format: "%.2f", $0) } ?? "—")
                .frame(width: 48, alignment: .trailing)
        }
        .font(theme.bodyFont.bold())
        .padding(.vertical, 8)
        .contentShape(Rectangle())
        .onTapGesture {
            if test.flag != nil { explaining = test }
        }
    }
}
```

## 11. About You

The four values in a settings `List`, read-only once complete and with an Edit button. `isComplete` tells the rest of your app, e.g. to unlock the walk test.

![About You, in light and dark mode](../images/templates/about-you.png)

```swift
// AboutYouSection.swift
import SwiftUI

struct AboutYouSection: View {
    @Binding var isComplete: Bool

    @Environment(\.trackerTheme) private var theme
    @State private var loading = true
    @State private var editing = false
    @State private var saving = false
    @State private var problem: String?
    @State private var birthDate = Date()
    @State private var hasBirthDate = false
    @State private var gender = ""
    @State private var height = ""
    @State private var weight = ""

    var body: some View {
        Section {
            Text("Used to personalise your metrics and to unlock the 6-minute walk test.")
                .font(theme.captionFont)
                .foregroundStyle(.secondary)

            if loading {
                ProgressView().frame(maxWidth: .infinity)
            } else if editing {
                DatePicker("Date of birth", selection: $birthDate, in: Self.oldest...Date(), displayedComponents: .date)
                    .onChange(of: birthDate) { hasBirthDate = true }
                Picker("Gender at birth", selection: $gender) {
                    Text("Select").tag("")
                    Text("Male").tag("male")
                    Text("Female").tag("female")
                }
                numberField("Height", unit: "cm", text: $height)
                numberField("Weight", unit: "kg", text: $weight)
                if let problem {
                    Text(problem).font(theme.captionFont).foregroundStyle(theme.error)
                }
            } else {
                LabeledContent("Age", value: "\(Calendar.current.dateComponents([.year], from: birthDate, to: Date()).year ?? 0)")
                LabeledContent("Gender at birth", value: gender.capitalized)
                LabeledContent("Height", value: "\(height) cm")
                LabeledContent("Weight", value: "\(weight) kg")
            }

            if !loading {
                Text(isComplete ? "Complete. Your metrics are personalised." : "Fill in all four fields to complete your profile.")
                    .font(theme.captionFont)
                    .foregroundStyle(isComplete ? theme.success : .secondary)
            }
        } header: {
            HStack {
                Text("About You").foregroundStyle(theme.sectionTitle)
                Spacer()
                if !loading {
                    if editing {
                        Button("Save") { Task { await save() } }
                            .disabled(saving || entered == nil)
                    } else {
                        Button("Edit") { editing = true }
                    }
                }
            }
        }
        .listRowBackground(theme.cardBackground)
        .task { await load() }
    }

    private func numberField(_ label: String, unit: String, text: Binding<String>) -> some View {
        HStack {
            Text(label)
            Spacer()
            TextField(unit, text: text)
                .keyboardType(.decimalPad)
                .multilineTextAlignment(.trailing)
        }
    }

    /// What was entered, if all four are valid.
    private var entered: Demographics? {
        guard hasBirthDate, !gender.isEmpty,
              let height = Self.number(height, in: 50...260),
              let weight = Self.number(weight, in: 10...400) else { return nil }
        return Demographics(
            dateOfBirth: kinetikosDayString(birthDate),
            genderAtBirth: gender, heightCm: height, weightKg: weight
        )
    }

    private func load() async {
        defer { loading = false }
        guard let saved = try? await KinetikosAPI.demographics() else {
            editing = true
            return
        }
        if let date = saved.dateOfBirth.flatMap(kinetikosDay) {
            birthDate = date
            hasBirthDate = true
        }
        gender = saved.genderAtBirth ?? ""
        height = saved.heightCm.map { $0.formatted() } ?? ""
        weight = saved.weightKg.map { $0.formatted() } ?? ""
        isComplete = saved.isComplete
        editing = !saved.isComplete
    }

    private func save() async {
        guard let entered else { return }
        saving = true
        defer { saving = false }
        do {
            isComplete = try await KinetikosAPI.saveDemographics(entered).isComplete
            editing = false
            problem = nil
        } catch {
            problem = "Couldn't save. Please try again."
        }
    }

    /// Accepts a comma as the decimal separator.
    private static func number(_ text: String, in range: ClosedRange<Double>) -> Double? {
        guard let value = Double(text.replacingOccurrences(of: ",", with: ".")), range.contains(value) else { return nil }
        return value
    }

    private static var oldest: Date {
        Calendar.current.date(byAdding: .year, value: -120, to: Date()) ?? .distantPast
    }
}
```

## 12. Gait Vitals

Yesterday's walking against the person's usual range, as on the tracKer app's Stats tab: a band for the usual range, a strip above and below it for outliers, and one point per metric, coloured typical, mild or outlier. Tapping a point gives its figures. With no walking yesterday, the graph is empty and says so. The ⓘ explains the card; `TrackerHelpButton` and `TrackerHelpSheet` are used by [Walking pattern](#13-walking-pattern) too.

![The Gait Vitals card, in light and dark mode](../images/templates/gait-vitals.png)

```swift
// GaitVitalsCard.swift
import SwiftUI

struct GaitVitalsCard: View {
    /// Nil shows the empty graph.
    let report: GaitVitalsReport?

    @Environment(\.trackerTheme) private var theme
    @State private var appeared = false
    @State private var selected: GaitMetric?
    @State private var showingHelp = false

    /// The outlier strips, the gap between them and the band, and a point.
    private let strip: CGFloat = 12
    private let gap: CGFloat = 5
    private let point: CGFloat = 12

    var body: some View {
        let vitals = report?.gaitVitals.vitals ?? []

        VStack(alignment: .leading, spacing: 12) {
            HStack(spacing: 8) {
                Text("Gait Vitals").font(theme.titleFont)
                TrackerHelpButton(label: "About Gait Vitals") { showingHelp = true }
                Spacer()
                if let day = report?.day {
                    Text(day.formatted(.dateTime.day().month(.abbreviated)))
                        .font(theme.emphasisFont)
                        .foregroundStyle(theme.sectionTitle)
                }
            }

            graph(vitals)
                .frame(height: 150)

            HStack {
                ForEach(vitals.isEmpty ? GaitMetric.allCases : vitals.map(\.metric)) { metric in
                    VStack(spacing: 2) {
                        Image(systemName: metric.symbol)
                            .font(.system(size: 14))
                            .foregroundStyle(theme.primary)
                            .frame(height: 18)
                        Text(metric.title)
                            .font(.system(size: 11))
                            .foregroundStyle(theme.secondaryText)
                            .lineLimit(1)
                            .minimumScaleFactor(0.7)
                    }
                    .frame(maxWidth: .infinity)
                    .opacity(selected == nil || selected == metric ? 1 : 0.4)
                }
            }

            Text(caption(vitals))
                .font(theme.bodyFont)
                .foregroundStyle(theme.secondaryText)
                .fixedSize(horizontal: false, vertical: true)
        }
        .foregroundStyle(theme.text)
        .trackerCard()
        .onAppear { appeared = true }
        .onChange(of: report?.date) { selected = nil }
        .sheet(isPresented: $showingHelp) {
            TrackerHelpSheet(title: "About Gait Vitals", text: Self.help)
        }
    }

    private func graph(_ vitals: [GaitVitals.Vital]) -> some View {
        GeometryReader { geo in
            let column = geo.size.width / CGFloat(max(vitals.count, 1))

            ZStack {
                VStack(spacing: gap) {
                    RoundedRectangle(cornerRadius: 5).fill(theme.error.opacity(0.10)).frame(height: strip)
                    RoundedRectangle(cornerRadius: 6).fill(theme.primary.opacity(0.12))
                    RoundedRectangle(cornerRadius: 5).fill(theme.error.opacity(0.10)).frame(height: strip)
                }

                ForEach(Array(vitals.enumerated()), id: \.element.id) { index, vital in
                    let color = color(vital.level)
                    Circle()
                        .fill(theme.cardBackground)
                        .overlay(Circle().stroke(color, lineWidth: 4))
                        .frame(width: point, height: point)
                        .scaleEffect(selected == vital.metric ? 1.4 : 1)
                        .shadow(color: color.opacity(0.4), radius: 4)
                        .position(
                            x: column * (CGFloat(index) + 0.5),
                            y: appeared ? y(vital.z, height: geo.size.height) : geo.size.height / 2
                        )
                        .animation(.easeOut(duration: 0.5).delay(Double(index) * 0.08), value: appeared)
                        .accessibilityLabel("\(vital.metric.title): \(label(vital.level))")
                }

                // One tap target per column.
                HStack(spacing: 0) {
                    ForEach(vitals) { vital in
                        Color.clear
                            .contentShape(Rectangle())
                            .onTapGesture { selected = selected == vital.metric ? nil : vital.metric }
                    }
                }
                .accessibilityHidden(true)
            }
        }
    }

    /// Where a point sits: outliers (|z| ≥ 2) in the strips, the rest in the band,
    /// mild ones (1 ≤ |z| < 2) at its edges.
    private func y(_ z: Double, height: CGFloat) -> CGFloat {
        let z = min(max(z, -3), 3)
        if z >= 2 { return strip / 2 * (1 - CGFloat(z - 2)) }
        if z <= -2 { return height - strip / 2 * (1 - CGFloat(-2 - z)) }
        let top = strip + gap + point / 2
        let bottom = height - strip - gap - point / 2
        let edge = (bottom - top) * 0.10
        if z > 1 { return top + edge * (2 - CGFloat(z)) }
        if z < -1 { return bottom - edge * (2 + CGFloat(z)) }
        return bottom - edge - (bottom - top - 2 * edge) * CGFloat((z + 1) / 2)
    }

    private func color(_ level: GaitVitals.Level) -> Color {
        switch level {
        case .typical: theme.primary
        case .mild: theme.warning
        case .outlier: theme.error
        }
    }

    private func label(_ level: GaitVitals.Level) -> String {
        switch level {
        case .typical: "Typical"
        case .mild: "Mild deviation"
        case .outlier: "Outside typical range"
        }
    }

    private func caption(_ vitals: [GaitVitals.Vital]) -> String {
        if let vital = vitals.first(where: { $0.metric == selected }) {
            let metric = vital.metric
            return "\(metric.title), \(label(vital.level).lowercased()): \(metric.formatted(vital.value)) \(metric.unit), "
                + "usually \(metric.formatted(vital.med)) \(metric.unit)."
        }
        guard let summary = report?.gaitVitals.summary else { return "No data recorded" }
        if summary.above.isEmpty && summary.below.isEmpty {
            return "All metrics are within your typical range. Your movement pattern is consistent."
        }
        var parts: [String] = []
        if summary.within > 0 {
            parts.append("\(summary.within) of \(summary.total) metrics are within range.")
        }
        if !summary.above.isEmpty {
            parts.append("\(names(summary.above)) \(summary.above.count == 1 ? "is" : "are") above your typical range, suggesting higher activity intensity.")
        }
        if !summary.below.isEmpty {
            parts.append("\(names(summary.below)) \(summary.below.count == 1 ? "is" : "are") below your typical range, suggesting reduced activity.")
        }
        return parts.joined(separator: " ")
    }

    private func names(_ metrics: [GaitMetric]) -> String {
        metrics.map(\.title).formatted(.list(type: .and))
    }

    static let help = """
        Gait Vitals compare yesterday's walking with your typical range across duration, steps, distance, speed, and effort. Your typical range comes from up to the previous 90 days of walking. If you didn't walk yesterday, the graph is empty.

        Green points are within your typical range. Orange points show mild deviations near the edge of your typical range. Red points are outside your typical range and may reflect an unusual walking day.
        """
}

/// The ⓘ beside a card's title.
struct TrackerHelpButton: View {
    let label: String
    let action: () -> Void
    @Environment(\.trackerTheme) private var theme

    var body: some View {
        Button(action: action) {
            Image(systemName: "info.circle")
                .font(.system(size: 14, weight: .medium))
                .foregroundStyle(theme.secondaryText)
        }
        .buttonStyle(.plain)
        .accessibilityLabel(label)
    }
}

/// What the ⓘ opens.
struct TrackerHelpSheet: View {
    let title: String
    let text: String
    @Environment(\.trackerTheme) private var theme
    @Environment(\.dismiss) private var dismiss

    var body: some View {
        NavigationStack {
            ScrollView {
                Text(text)
                    .font(theme.bodyFont)
                    .foregroundStyle(theme.text)
                    .frame(maxWidth: .infinity, alignment: .leading)
                    .padding(16)
            }
            .background(theme.screenBackground)
            .navigationTitle(title)
            .navigationBarTitleDisplayMode(.inline)
            .toolbar {
                ToolbarItem(placement: .confirmationAction) {
                    Button("Done") { dismiss() }
                }
            }
        }
        .presentationDetents([.medium, .large])
    }
}
```

## 13. Walking pattern

When the person usually walks, one metric at a time: a bar for each hour of the day and for each day of the week, the median of up to 90 days. The weekly chart's line is the average of its seven bars. Touching a bar gives its value.

![The walking pattern cards, in light and dark mode](../images/templates/walking-pattern.png)

```swift
// WalkingPatternCards.swift
import SwiftUI
import Charts

struct WalkingPatternCards: View {
    let report: GaitVitalsReport
    @State private var metric: GaitMetric = .steps

    var body: some View {
        VStack(spacing: 16) {
            Picker("Metric", selection: $metric) {
                ForEach(GaitMetric.allCases) { Text($0.title).tag($0) }
            }
            .pickerStyle(.segmented)

            DailyPatternCard(metric: metric, values: report.dailyPattern[metric])
            WeeklyPatternCard(metric: metric, values: report.weeklyPattern[metric])
        }
    }
}

struct DailyPatternCard: View {
    let metric: GaitMetric
    /// 24 values, midnight first.
    let values: [Double?]

    @Environment(\.trackerTheme) private var theme
    @State private var hour: Int?
    @State private var showingHelp = false

    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            PatternHeader(title: "Daily \(metric.title) Pattern", metric: metric, detail: detail) { showingHelp = true }

            if values.contains(where: { ($0 ?? 0) > 0 }) {
                Chart {
                    ForEach(Array(values.enumerated()), id: \.offset) { slot, value in
                        if let value {
                            BarMark(x: .value("Hour", slot), y: .value(metric.title, value), width: .fixed(8))
                                .foregroundStyle(theme.primary.gradient)
                                .cornerRadius(3)
                                .opacity(hour == nil || hour == slot ? 1 : 0.4)
                        }
                    }
                }
                .chartXScale(domain: -0.5...23.5)
                .chartYAxis(.hidden)
                .chartXAxis {
                    AxisMarks(values: [0, 6, 12, 18]) { value in
                        AxisGridLine(stroke: StrokeStyle(lineWidth: 1, dash: [2, 3]))
                            .foregroundStyle(theme.separator)
                        AxisValueLabel {
                            if let slot = value.as(Int.self) {
                                Text(Self.start(of: slot).formatted(.dateTime.hour()))
                                    .font(.system(size: 11))
                                    .foregroundStyle(theme.secondaryText)
                            }
                        }
                    }
                }
                .chartXSelection(value: $hour)
                .frame(height: 180)
            } else {
                EmptyPattern()
            }
        }
        .foregroundStyle(theme.text)
        .trackerCard()
        .onChange(of: metric) { hour = nil }
        .sheet(isPresented: $showingHelp) {
            TrackerHelpSheet(title: "About \(metric.title)", text: metric.help)
        }
    }

    private var detail: String {
        guard let hour, values.indices.contains(hour), let value = values[hour] else {
            return "Your usual \(metric.title.lowercased()) in each hour of the day"
        }
        let time = Date.FormatStyle.dateTime.hour().minute()
        return "\(Self.start(of: hour).formatted(time)) – \(Self.start(of: hour + 1).formatted(time)): "
            + "\(metric.formatted(value)) \(metric.unit)"
    }

    private static func start(of hour: Int) -> Date {
        Calendar.current.startOfDay(for: .now).addingTimeInterval(TimeInterval(hour) * 3600)
    }
}

struct WeeklyPatternCard: View {
    let metric: GaitMetric
    /// 7 values, Monday first.
    let values: [Double?]

    @Environment(\.trackerTheme) private var theme
    @State private var day: Int?
    @State private var showingHelp = false

    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            PatternHeader(title: "Weekly \(metric.title)", metric: metric, detail: detail) { showingHelp = true }

            if values.contains(where: { ($0 ?? 0) > 0 }) {
                Chart {
                    ForEach(Array(values.enumerated()), id: \.offset) { slot, value in
                        if let value {
                            BarMark(x: .value("Day", slot), y: .value(metric.title, value), width: .fixed(18))
                                .foregroundStyle(theme.primary.gradient)
                                .cornerRadius(4)
                                .opacity(day == nil || day == slot ? 1 : 0.4)
                        }
                    }
                    if let average {
                        RuleMark(y: .value("Average", average))
                            .foregroundStyle(theme.warning)
                            .lineStyle(StrokeStyle(lineWidth: 3, lineCap: .round))
                    }
                }
                .chartXScale(domain: -0.5...6.5)
                .chartYAxis(.hidden)
                .chartXAxis {
                    AxisMarks(values: Array(0..<7)) { value in
                        AxisValueLabel {
                            if let slot = value.as(Int.self) {
                                Text(Calendar.current.veryShortWeekdaySymbols[(slot + 1) % 7])
                                    .font(.system(size: 12, weight: .semibold))
                                    .foregroundStyle(theme.secondaryText)
                            }
                        }
                    }
                }
                .chartXSelection(value: $day)
                .frame(height: 150)
            } else {
                EmptyPattern()
            }
        }
        .foregroundStyle(theme.text)
        .trackerCard()
        .onChange(of: metric) { day = nil }
        .sheet(isPresented: $showingHelp) {
            TrackerHelpSheet(title: "About \(metric.title)", text: metric.help)
        }
    }

    /// The average of the seven bars.
    private var average: Double? {
        let known = values.compactMap { $0 }
        return known.isEmpty ? nil : known.reduce(0, +) / Double(known.count)
    }

    private var detail: String {
        if let day, values.indices.contains(day), let value = values[day] {
            // Monday first here; weekdaySymbols start on Sunday.
            return "\(Calendar.current.weekdaySymbols[(day + 1) % 7]): \(metric.formatted(value)) \(metric.unit)"
        }
        return average.map { "Average \(metric.formatted($0)) \(metric.unit)" } ?? " "
    }
}

private struct PatternHeader: View {
    let title: String
    let metric: GaitMetric
    let detail: String
    let onHelp: () -> Void
    @Environment(\.trackerTheme) private var theme

    var body: some View {
        VStack(alignment: .leading, spacing: 4) {
            HStack(spacing: 8) {
                Text(title).font(theme.titleFont)
                TrackerHelpButton(label: "About \(metric.title)", action: onHelp)
            }
            Text(detail)
                .font(theme.captionFont)
                .foregroundStyle(theme.secondaryText)
        }
    }
}

private struct EmptyPattern: View {
    @Environment(\.trackerTheme) private var theme

    var body: some View {
        Text("Not enough walking yet to show a pattern.")
            .font(theme.bodyFont)
            .foregroundStyle(theme.secondaryText)
            .frame(maxWidth: .infinity, minHeight: 80)
    }
}

extension GaitMetric {
    /// What the ⓘ on the pattern cards says.
    var help: String {
        let about = switch self {
        case .duration:
            "Duration is the time you spend walking, shown in minutes. It adds together the time taken by each step detected as you walk."
        case .steps:
            "Step count is the number of steps you take while walking, detected from the movement your phone's motion sensors record."
        case .distance:
            "Distance is how far you walk, shown in metres. The length of each step is estimated from your phone's motion sensors, and the lengths added together."
        case .speed:
            "Speed is how fast you walk, shown in metres per second, estimated from the length and timing of your steps."
        case .vigour:
            "Effort measures how much work your body does while walking, combining how briskly you walk with how long you walk for. It's measured in MET-minutes: a MET compares the energy you use while moving with the energy you use at rest, so walking for 10 minutes at 3 METs adds up to 30 MET-minutes."
        }
        return about + """


            Each bar shows your median over up to your last 90 days: for each hour of the day on the daily chart, and for each day of the week on the weekly chart. Only hours when you walked are counted, so a bar shows what's usual when you do walk at that time, not how often you walk then. The median is the middle value, so one unusual day has little effect.

            On the weekly chart, the line shows the average of the seven bars.
            """
    }
}
```

## 14. Walking this week

`RecordedWeekCard` ([Today's activity](#6-todays-activity-and-this-week)) with Kinetikos' figures: each bar is how much of the day was walking, once Kinetikos has analysed the recording. A day not analysed yet has no bar, and a partly analysed one is lighter, since it can still grow. The average counts only the days that won't change. Tapping a day shows its walking time beside its recorded time. Until Kinetikos answers, or when it has no analysis for the participant yet, the card shows recorded time instead. Analysis finishes with nothing on the phone to hear about it, so the card looks again whenever the app comes back to the foreground.

![The walking-week card, in light and dark mode](../images/templates/walking-week.png)

```swift
// WalkingWeekCard.swift
import SwiftUI
import TrackerSDK

struct WalkingWeekCard: View {
    @Environment(TrackerModel.self) private var model
    @Environment(\.trackerTheme) private var theme
    @Environment(\.scenePhase) private var scenePhase
    @State private var week: WalkingWeek?
    @State private var selected: Date?

    private let plotHeight: CGFloat = 72

    var body: some View {
        let columns = self.columns
        let tallest = max(columns.compactMap(\.minutes).max() ?? 0, 1)
        let settled = columns.filter(\.countsInAverage).compactMap(\.minutes)
        let average = settled.isEmpty ? 0 : Int((settled.reduce(0, +) / Double(settled.count)).rounded())

        VStack(alignment: .leading, spacing: 16) {
            HStack {
                Text("This week").font(theme.titleFont)
                Spacer()
                Text("avg \(average) min").font(theme.captionFont).foregroundStyle(theme.secondaryText)
            }

            HStack(alignment: .bottom, spacing: 8) {
                ForEach(columns) { column in
                    VStack(spacing: 4) {
                        Spacer(minLength: 0)
                        if let minutes = column.minutes {
                            RoundedRectangle(cornerRadius: 4)
                                .fill(column.isToday ? AnyShapeStyle(theme.primary.gradient) : AnyShapeStyle(theme.primary.opacity(0.25)))
                                .opacity(column.analysis == .partial ? 0.5 : 1)
                                .frame(height: max(2, plotHeight * CGFloat(minutes / tallest)))
                        }
                        Text(column.day.formatted(.dateTime.weekday(.narrow)))
                            .font(.system(size: 12, weight: .semibold))
                            .foregroundStyle(selected == column.day ? theme.text : theme.secondaryText)
                            .frame(height: 18)
                    }
                    .frame(maxWidth: .infinity)
                    .contentShape(Rectangle())
                    .onTapGesture { selected = selected == column.day ? nil : column.day }
                    .accessibilityElement(children: .ignore)
                    .accessibilityLabel("\(column.day.formatted(.dateTime.weekday(.wide))), \(describe(column))")
                }
            }
            .frame(height: plotHeight + 22)

            if let column = columns.first(where: { $0.day == selected }) {
                let name = column.isToday ? "Today" : column.day.formatted(.dateTime.weekday(.wide).day().month(.abbreviated))
                Text("\(name): \(describe(column))")
                    .font(theme.captionFont)
                    .foregroundStyle(theme.secondaryText)
            }
        }
        .foregroundStyle(theme.text)
        .trackerCard()
        .task(id: model.status?.sync.lastSyncedAt) { await load() }
        .onChange(of: scenePhase) { _, phase in
            if phase == .active { Task { await load() } }
        }
    }

    private func load() async {
        if let fresh = try? await KinetikosAPI.walkingWeek() { week = fresh }
    }

    private struct Column: Identifiable {
        let day: Date
        /// The bar: walking time when `analysis` is set, recorded time otherwise. Nil, no bar.
        let minutes: Double?
        let recorded: Double
        let analysis: WalkingWeek.Analysis?

        var id: Date { day }
        var isToday: Bool { Calendar.current.isDateInToday(day) }
        /// A day still being analysed would drag the average down until it caught up.
        var countsInAverage: Bool { minutes != nil && (analysis?.isSettled ?? true) }
    }

    /// The phone's seven days, with Kinetikos' figures where it has them.
    private var columns: [Column] {
        let walking = week?.hasWalkingTime == true
        return model.recordedDays.map { local in
            let phone = Double(local.totalSeconds) / 60
            guard let server = week?.days.first(where: { $0.date == kinetikosDayString(local.day) }) else {
                return Column(day: local.day, minutes: phone, recorded: phone, analysis: nil)
            }
            // Uploads reach Kinetikos with a delay, so today takes the larger figure.
            let recorded = Calendar.current.isDateInToday(local.day) ? max(server.totalMinutes, phone) : server.totalMinutes
            guard walking else {
                return Column(day: local.day, minutes: recorded, recorded: recorded, analysis: nil)
            }
            return Column(day: local.day, minutes: server.processed?.walkingMinutes, recorded: recorded, analysis: server.processed?.status)
        }
    }

    private func describe(_ column: Column) -> String {
        let recorded = Int(column.recorded.rounded())
        guard let analysis = column.analysis else {
            return column.minutes.map { "\(Int($0.rounded())) min" } ?? "No data"
        }
        var text: String
        if analysis == .pending {
            text = "Processing… \(recorded) min recorded"
        } else if let walking = column.minutes.map({ Int($0.rounded()) }) {
            text = analysis == .partial
                ? "\(walking) min walking so far · \(recorded) min recorded"
                : "\(walking) min walking · \(recorded) min recorded"
        } else {
            text = "No data · \(recorded) min recorded"
        }
        if analysis == .failed { text += ". Couldn't analyse some recordings." }
        return text
    }
}
```

## 15. Putting it together

Four tabs, like the tracKer app: Today, Walk, Stats and Settings. The Consent screen opens by itself while Consent is missing.

![The Stats tab, in light and dark mode](../images/templates/stats-tab.png)

```swift
// TrackerTabs.swift
import SwiftUI
import TrackerSDK

struct TrackerTabs: View {
    @State private var model = TrackerModel()
    @State private var tab = 0
    @State private var showConsent = false
    @State private var aboutYouComplete = false
    @Environment(\.trackerTheme) private var theme
    @Environment(\.scenePhase) private var scenePhase

    var body: some View {
        TabView(selection: $tab) {
            NavigationStack {
                ScrollView {
                    VStack(spacing: 16) {
                        TrackerNotice { showConsent = true }
                        RecordedTodayCard()
                        RecordWalkCard { tab = 1 }
                        WalkingWeekCard()
                    }
                    .padding(16)
                }
                .background(theme.screenBackground)
                .navigationTitle("Today")
                .toolbar { ToolbarItem { TrackerStatusBadge() } }
            }
            .tabItem { Label("Today", systemImage: "house") }
            .tag(0)

            WalkSessionView(walkTestLocked: !aboutYouComplete) { tab = 3 }
                .tabItem { Label("Walk", systemImage: "figure.walk") }
                .tag(1)

            NavigationStack {
                TrackerStatsView()
                    .navigationTitle("Stats")
            }
            .tabItem { Label("Stats", systemImage: "chart.bar") }
            .tag(2)

            NavigationStack {
                List {
                    AboutYouSection(isComplete: $aboutYouComplete)
                    CloudSyncSection()
                    TrackerPermissionsSection()
                    ParticipationSection(onGiveConsent: { showConsent = true }) {
                        // Your own sign-out goes here.
                    }
                    TrackerSupportSection()
                }
                .scrollContentBackground(.hidden)
                .background(theme.screenBackground)
                .navigationTitle("Settings")
            }
            .tabItem { Label("Settings", systemImage: "gearshape") }
            .tag(3)
        }
        .tint(theme.primary)
        .environment(model)
        .task { await model.follow() }
        .task { aboutYouComplete = (try? await KinetikosAPI.demographics())?.isComplete ?? false }
        .onChange(of: scenePhase) { _, phase in
            if phase == .active { Task { await model.refresh() } }
        }
        .onChange(of: model.status?.state) { _, state in
            if state == .needsConsent { showConsent = true }
        }
        .fullScreenCover(isPresented: $showConsent) {
            TrackerConsentView(onDone: { showConsent = false }, onNotNow: { showConsent = false })
        }
    }
}

/// Gait Vitals, the walking pattern and walk-test results, as on the tracKer app's Stats tab.
struct TrackerStatsView: View {
    @Environment(\.trackerTheme) private var theme
    @Environment(\.scenePhase) private var scenePhase
    @State private var report: GaitVitalsReport?
    @State private var loading = true
    @State private var failed = false

    var body: some View {
        ScrollView {
            VStack(spacing: 16) {
                if let report {
                    GaitVitalsCard(report: report)
                    if report.hasPattern {
                        WalkingPatternCards(report: report)
                    }
                } else if loading {
                    ProgressView().frame(maxWidth: .infinity).padding(.vertical, 40)
                } else if failed {
                    Text("Couldn't load your Gait Vitals. Pull down to try again.")
                        .font(theme.bodyFont)
                        .foregroundStyle(theme.secondaryText)
                        .trackerCard()
                }

                WalkTestResultsCard()

                Text("Data computed from your last 90 days of walking activity.")
                    .font(theme.captionFont)
                    .foregroundStyle(theme.secondaryText)
            }
            .padding(16)
        }
        .background(theme.screenBackground)
        .refreshable { await load() }
        .task { await load() }
        // Yesterday moves on at midnight.
        .onChange(of: scenePhase) { _, phase in
            if phase == .active { Task { await load() } }
        }
    }

    private func load() async {
        defer { loading = false }
        do {
            report = try await KinetikosAPI.gaitVitals()
            failed = false
        } catch {
            failed = true
        }
    }
}
```
