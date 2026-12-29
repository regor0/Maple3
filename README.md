import Charts

// Maple Vacuum Monitor
// Single-file SwiftUI starter app. All displayed readings are simulated until
// a gateway transport (Wi-Fi/HTTP, MQTT, or Bluetooth) is connected.

@main
struct MapleVacuumMonitorApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}

struct NodeReading: Identifiable {
    let id: Int
    var vacuumInHg: Double
    var temperatureF: Double
    var barometricInHg: Double
    var batteryVolts: Double
    var rssi: Int
    var lastSeen: Date
    var online: Bool
}

struct HistoryPoint: Identifiable {
    let id = UUID()
    let time: Date
    let value: Double
}

enum DashboardTab: String, CaseIterable {
    case overview = "Overview"
    case nodes = "Nodes"
    case trends = "Trends"
    case alerts = "Alerts"

    var symbol: String {
        switch self {
        case .overview: return "gauge.with.dots.needle.67percent"
        case .nodes: return "dot.radiowaves.left.and.right"
        case .trends: return "chart.xyaxis.line"
        case .alerts: return "bell"
        }
    }
}

@MainActor
final class MonitorStore: ObservableObject {
    @Published var selectedTab: DashboardTab = .overview
    @Published var nodes: [NodeReading] = (1...10).map { i in
        NodeReading(
            id: i,
            vacuumInHg: [-25.2, -24.8, -25.0, -23.9, -24.5, -18.2, -25.1, -24.7, -24.3, -25.0][i - 1],
            temperatureF: [34.2, 34.8, 35.1, 33.9, 34.5, 36.0, 34.1, 34.7, 35.0, 34.4][i - 1],
            barometricInHg: [29.91, 29.92, 29.90, 29.91, 29.89, 29.90, 29.91, 29.92, 29.90, 29.91][i - 1],
            batteryVolts: [3.18, 3.16, 3.20, 3.14, 3.19, 3.11, 3.21, 3.17, 3.15, 3.20][i - 1],
            rssi: [-82, -78, -85, -80, -88, -91, -76, -83, -86, -79][i - 1],
            lastSeen: Date(),
            online: true
        )
    }

    // Central gateway reference sensors (simulated until hardware is connected).
    @Published var gatewayTemperatureF: Double = 35.4
    @Published var gatewayBarometerInHg: Double = 29.92
    @Published var gatewayOnline = true

    @Published var demoMode = true
    @Published var history: [HistoryPoint] = (0..<24).map { hour in
        HistoryPoint(
            time: Calendar.current.date(byAdding: .hour, value: hour - 23, to: Date()) ?? Date(),
            value: -24.0 - 0.8 * sin(Double(hour) / 3.2)
        )
    }

    var onlineCount: Int { nodes.filter(\.online).count }
    var averageVacuum: Double { nodes.map(\.vacuumInHg).reduce(0, +) / Double(max(nodes.count, 1)) }
    var averageTemperature: Double { nodes.map(\.temperatureF).reduce(0, +) / Double(max(nodes.count, 1)) }
    var averageBarometer: Double { nodes.map(\.barometricInHg).reduce(0, +) / Double(max(nodes.count, 1)) }
    var lowestVacuumMagnitude: Double { nodes.map(\.vacuumInHg).max() ?? 0 } // closest to zero = weakest vacuum
    var strongestVacuum: Double { nodes.map(\.vacuumInHg).min() ?? 0 }

    var alertCount: Int {
        nodes.filter { !$0.online || $0.vacuumInHg > -20 || $0.batteryVolts < 3.0 }.count
    }

    func refreshDemo() {
        guard demoMode else { return }
        for index in nodes.indices {
            nodes[index].lastSeen = Date()
        }
    }
}

struct ContentView: View {
    @StateObject private var store = MonitorStore()

    var body: some View {
        TabView(selection: $store.selectedTab) {
            OverviewView(store: store)
                .tabItem { Label("Overview", systemImage: DashboardTab.overview.symbol) }
                .tag(DashboardTab.overview)
            NodesView(store: store)
                .tabItem { Label("Nodes", systemImage: DashboardTab.nodes.symbol) }
                .tag(DashboardTab.nodes)
            TrendsView(store: store)
                .tabItem { Label("Trends", systemImage: DashboardTab.trends.symbol) }
                .tag(DashboardTab.trends)
            AlertsView(store: store)
                .tabItem { Label("Alerts", systemImage: DashboardTab.alerts.symbol) }
                .tag(DashboardTab.alerts)
        }
        .tint(.green)
    }
}

struct OverviewView: View {
    @ObservedObject var store: MonitorStore

    var body: some View {
        NavigationStack {
            ScrollView {
                VStack(alignment: .leading, spacing: 18) {
                    if store.demoMode {
                        Label("DEMO DATA — not connected to sensors", systemImage: "info.circle.fill")
                            .font(.footnote.weight(.semibold))
                            .foregroundStyle(.orange)
                            .padding(12)
                            .frame(maxWidth: .infinity, alignment: .leading)
                            .background(.orange.opacity(0.10), in: RoundedRectangle(cornerRadius: 12))
                    }

                    LazyVGrid(columns: [GridItem(.flexible()), GridItem(.flexible())], spacing: 12) {
                        MetricCard(title: "Average vacuum", value: store.averageVacuum.formatted(.number.precision(.fractionLength(1))), unit: "inHg", icon: "gauge", color: .green)
                        MetricCard(title: "Nodes online", value: "\(store.onlineCount)/\(store.nodes.count)", unit: "nodes", icon: "dot.radiowaves.left.and.right", color: .blue)
                        MetricCard(title: "Average temperature", value: store.averageTemperature.formatted(.number.precision(.fractionLength(1))), unit: "°F", icon: "thermometer", color: .orange)
                        MetricCard(title: "Barometric pressure", value: store.averageBarometer.formatted(.number.precision(.fractionLength(2))), unit: "inHg", icon: "barometer", color: .purple)
                        MetricCard(title: "Weakest vacuum", value: store.lowestVacuumMagnitude.formatted(.number.precision(.fractionLength(1))), unit: "inHg", icon: "exclamationmark.triangle", color: .orange)
                        MetricCard(title: "Active alerts", value: "\(store.alertCount)", unit: "alerts", icon: "bell.badge", color: store.alertCount == 0 ? .green : .red)
                    }

                    VStack(alignment: .leading, spacing: 12) {
                        HStack {
                            Text("Central gateway").font(.headline)
                            Spacer()
                            Label(store.gatewayOnline ? "Online" : "Offline", systemImage: store.gatewayOnline ? "checkmark.circle.fill" : "xmark.circle.fill")
                                .font(.caption.weight(.medium))
                                .foregroundStyle(store.gatewayOnline ? .green : .red)
                        }
                        LazyVGrid(columns: [GridItem(.flexible()), GridItem(.flexible())], spacing: 10) {
                            MetricCard(title: "Gateway temperature", value: store.gatewayTemperatureF.formatted(.number.precision(.fractionLength(1))), unit: "°F", icon: "thermometer", color: .orange)
                            MetricCard(title: "Gateway barometric pressure", value: store.gatewayBarometerInHg.formatted(.number.precision(.fractionLength(2))), unit: "inHg", icon: "barometer", color: .purple)
                        }
                    }
                    .padding()
                    .background(.thinMaterial, in: RoundedRectangle(cornerRadius: 16))

                    VStack(alignment: .leading, spacing: 10) {
                        HStack {
                            Text("Vacuum by node").font(.headline)
                            Spacer()
                            Text("inHg").font(.caption).foregroundStyle(.secondary)
                        }
                        ForEach(store.nodes) { node in
                            NodeVacuumBar(node: node)
                        }
                    }
                    .padding()
                    .background(.thinMaterial, in: RoundedRectangle(cornerRadius: 16))

                    HStack {
                        Text("System health").font(.headline)
                        Spacer()
                        Label(store.onlineCount == 10 ? "All nodes reporting" : "Connection issue", systemImage: store.onlineCount == 10 ? "checkmark.circle.fill" : "exclamationmark.circle.fill")
                            .font(.caption.weight(.medium))
                            .foregroundStyle(store.onlineCount == 10 ? .green : .orange)
                    }
                    .padding()
                    .background(.thinMaterial, in: RoundedRectangle(cornerRadius: 16))
                }
                .padding()
            }
            .background(Color(uiColor: .systemGroupedBackground))
            .navigationTitle("Maple Vacuum")
            .toolbar {
                ToolbarItem(placement: .topBarTrailing) {
                    Button { store.refreshDemo() } label: { Image(systemName: "arrow.clockwise") }
                        .accessibilityLabel("Refresh readings")
                }
            }
        }
    }
}

struct MetricCard: View {
    let title: String
    let value: String
    let unit: String
    let icon: String
    let color: Color

    var body: some View {
        VStack(alignment: .leading, spacing: 8) {
            Image(systemName: icon).font(.title3).foregroundStyle(color)
            Text(title).font(.caption).foregroundStyle(.secondary)
            Text(value).font(.system(size: 27, weight: .bold, design: .rounded)).minimumScaleFactor(0.7).lineLimit(1)
            Text(unit).font(.caption2).foregroundStyle(.secondary)
        }
        .frame(maxWidth: .infinity, minHeight: 118, alignment: .leading)
        .padding()
        .background(.background, in: RoundedRectangle(cornerRadius: 16))
    }
}

struct NodeVacuumBar: View {
    let node: NodeReading
    var body: some View {
        HStack(spacing: 10) {
            Text("Node \(node.id)").font(.caption.weight(.medium)).frame(width: 54, alignment: .leading)
            GeometryReader { proxy in
                ZStack(alignment: .leading) {
                    Capsule().fill(Color.secondary.opacity(0.15))
                    Capsule().fill(node.vacuumInHg > -20 ? Color.orange : Color.green)
                        .frame(width: proxy.size.width * min(abs(node.vacuumInHg) / 30, 1))
                }
            }
            .frame(height: 9)
            Text(node.vacuumInHg, format: .number.precision(.fractionLength(1)))
                .font(.caption.monospacedDigit()).frame(width: 52, alignment: .trailing)
        }
    }
}

struct NodesView: View {
    @ObservedObject var store: MonitorStore
    var body: some View {
        NavigationStack {
            List(store.nodes) { node in
                NavigationLink {
                    NodeDetailView(node: node)
                } label: {
                    HStack(spacing: 12) {
                        Circle().fill(node.online ? .green : .red).frame(width: 10, height: 10)
                        VStack(alignment: .leading, spacing: 4) {
                            Text("Node \(node.id)").font(.headline)
                            Text("Vacuum \(node.vacuumInHg, specifier: "%.1f") inHg · \(node.temperatureF, specifier: "%.1f") °F")
                                .font(.caption).foregroundStyle(.secondary)
                        }
                        Spacer()
                        VStack(alignment: .trailing, spacing: 4) {
                            Text("\(node.barometricInHg, specifier: "%.2f") inHg").font(.subheadline.monospacedDigit())
                            Text("\(node.batteryVolts, specifier: "%.2f") V").font(.caption).foregroundStyle(.secondary)
                        }
                    }
                    .padding(.vertical, 4)
                }
            }
            .navigationTitle("All 10 Nodes")
        }
    }
}

struct NodeDetailView: View {
    let node: NodeReading
    var body: some View {
        List {
            Section("Measurements") {
                LabeledContent("Vacuum", value: "\(node.vacuumInHg, specifier: "%.2f") inHg")
                LabeledContent("Temperature", value: "\(node.temperatureF, specifier: "%.1f") °F")
                LabeledContent("Barometric pressure", value: "\(node.barometricInHg, specifier: "%.2f") inHg")
            }
            Section("Node diagnostics") {
                LabeledContent("Battery", value: "\(node.batteryVolts, specifier: "%.2f") V")
                LabeledContent("LoRa signal (RSSI)", value: "\(node.rssi) dBm")
                LabeledContent("Connection", value: node.online ? "Online" : "Offline")
                LabeledContent("Last report", value: node.lastSeen.formatted(date: .omitted, time: .standard))
            }
        }
        .navigationTitle("Node \(node.id)")
    }
}

struct TrendsView: View {
    @ObservedObject var store: MonitorStore
    @State private var selectedMetric = "Vacuum"

    private var chartData: [(Date, Double)] {
        switch selectedMetric {
        case "Temperature":
            return store.history.map { ($0.time, 34.5 + 1.2 * sin($0.time.timeIntervalSince1970 / 5000)) }
        case "Barometer":
            return store.history.map { ($0.time, 29.90 + 0.03 * sin($0.time.timeIntervalSince1970 / 9000)) }
        default:
            return store.history.map { ($0.time, $0.value) }
        }
    }

    private var unit: String {
        selectedMetric == "Vacuum" ? "inHg" : (selectedMetric == "Temperature" ? "°F" : "inHg")
    }

    var body: some View {
        NavigationStack {
            VStack(alignment: .leading, spacing: 16) {
                Picker("Measurement", selection: $selectedMetric) {
                    Text("Vacuum").tag("Vacuum")
                    Text("Temperature").tag("Temperature")
                    Text("Barometer").tag("Barometer")
                }
                .pickerStyle(.segmented)

                Text("\(selectedMetric) history").font(.headline)
                Chart {
                    ForEach(Array(chartData.enumerated()), id: \.offset) { _, point in
                        LineMark(x: .value("Time", point.0), y: .value(unit, point.1))
                            .interpolationMethod(.catmullRom)
                    }
                }
                .chartYScale(domain: .automatic(includesZero: false))
                .frame(height: 260)
                .padding()
                .background(.background, in: RoundedRectangle(cornerRadius: 16))

                Text("Trend charts use sample data in this starter build. Live history will be populated by the gateway after integration.")
                    .font(.footnote).foregroundStyle(.secondary)
                Spacer()
            }
            .padding()
            .background(Color(uiColor: .systemGroupedBackground))
            .navigationTitle("Trends")
        }
    }
}

struct AlertsView: View {
    @ObservedObject var store: MonitorStore
    var body: some View {
        NavigationStack {
            List {
                Section("Current conditions") {
                    ForEach(store.nodes.filter { !$0.online || $0.vacuumInHg > -20 || $0.batteryVolts < 3.0 }) { node in
                        Label {
                            VStack(alignment: .leading) {
                                Text("Node \(node.id)")
                                Text(alertDescription(node)).font(.caption).foregroundStyle(.secondary)
                            }
                        } icon: {
                            Image(systemName: "exclamationmark.triangle.fill").foregroundStyle(.orange)
                        }
                    }
                    if store.alertCount == 0 {
                        Label("No active alerts", systemImage: "checkmark.circle.fill").foregroundStyle(.green)
                    }
                }
                Section("Alert thresholds") {
                    LabeledContent("Weak vacuum", value: "Above -20.0 inHg")
                    LabeledContent("Low battery", value: "Below 3.00 V")
                    LabeledContent("Node offline", value: "No recent report")
                }
                Section {
                    Text("Thresholds are starter defaults. They should be confirmed against your vacuum system and sensor specifications before relying on alarms.")
                        .font(.footnote).foregroundStyle(.secondary)
                }
            }
            .navigationTitle("Alerts")
        }
    }

    private func alertDescription(_ node: NodeReading) -> String {
        if !node.online { return "Node is not reporting" }
        if node.vacuumInHg > -20 { return "Vacuum is weaker than -20.0 inHg" }
        return "Battery is below 3.00 V"
    }
}
