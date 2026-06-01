[01/06, 22:30] Yaxye Axmed: import SwiftUI

extension Color {
    static let hilibPrimary = Color(#colorLiteral(red: 0.576, green: 0.184, blue: 0.184, alpha: 1.0)) // #932F2F
    static let hilibSecondary = Color(#colorLiteral(red: 0.961, green: 0.902, blue: 0.878, alpha: 1.0)) // #F5E6E0
    static let hilibAccent = Color(#colorLiteral(red: 0.831, green: 0.686, blue: 0.216, alpha: 1.0)) // #D4AF37
    static let hilibBackground = Color(#colorLiteral(red: 1.0, green: 0.973, blue: 0.949, alpha: 1.0)) // #FFF8F3
    static let hilibText = Color(#colorLiteral(red: 0.173, green: 0.094, blue: 0.063, alpha: 1.0)) // #2C1810
}
[01/06, 22:30] Yaxye Axmed: import Foundation

// MARK: - Meat Model
struct Meat: Identifiable, Hashable {
    let id = UUID()
    let name: String // Somali name
    let englishName: String
    let description: String
    let emoji: String
    let imageName: String
    
    static let samples = [
        Meat(name: "Hilib Ari", englishName: "Goat", description: "Hilib ari nadiif ah iyo qalafsan", emoji: "🐐", imageName: "goat_meat"),
        Meat(name: "Hilib Geel", englishName: "Camel", description: "Hilib geel quwi iyo maxaad", emoji: "🐪", imageName: "camel_meat"),
        Meat(name: "Digaag", englishName: "Chicken", description: "Digaag cusub iyo nadiif", emoji: "🐔", imageName: "chicken_meat")
    ]
}

// MARK: - User Information Model
struct UserInformation: Codable {
    var fullName: String = ""
    var phoneNumber: String = ""
    var address: String = ""
    
    var isValid: Bool {
        !fullName.trimmingCharacters(in: .whitespaces).isEmpty &&
        !phoneNumber.trimmingCharacters(in: .whitespaces).isEmpty &&
        !address.trimmingCharacters(in: .whitespaces).isEmpty
    }
}

// MARK: - Order Model
struct Order: Identifiable, Codable {
    let id = UUID()
    var meatType: Meat?
    var weight: Double = 0.5
    var deliveryOption: DeliveryOption = .homeDelivery
    var userInfo: UserInformation = UserInformation()
    var paymentMethod: PaymentMethod = .cash
    var totalPrice: Double = 0.0
    
    var isComplete: Bool {
        meatType != nil && userInfo.isValid
    }
}

// MARK: - Delivery Option
enum DeliveryOption: String, Codable {
    case homeDelivery = "Guriga"
    case pickup = "Pickup"
}

// MARK: - Payment Method
enum PaymentMethod: String, Codable {
    case cash = "Cash"
    case card = "Card"
}
[01/06, 22:31] Yaxye Axmed: import SwiftUI
import Combine

@Observable
class OrderViewModel {
    var currentStep: Int = 0
    var order: Order = Order()
    
    let steps = ["Welcome", "Meat", "Weight", "Delivery", "Info", "Payment", "Summary", "Confirmation"]
    
    var canProceed: Bool {
        switch currentStep {
        case 0: return true // Welcome
        case 1: return order.meatType != nil // Meat selected
        case 2: return order.weight > 0 // Weight selected
        case 3: return true // Delivery selected
        case 4: return order.userInfo.isValid // User info valid
        case 5: return true // Payment selected
        case 6: return order.isComplete // Summary
        case 7: return true // Confirmation
        default: return false
        }
    }
    
    func nextStep() {
        if currentStep < steps.count - 1 {
            withAnimation {
                currentStep += 1
            }
        }
    }
    
    func previousStep() {
        if currentStep > 0 {
            withAnimation {
                currentStep -= 1
            }
        }
    }
    
    func calculatePrice() {
        guard let meat = order.meatType else { return }
        let basePrice = 25.0
        order.totalPrice = basePrice * order.weight
    }
    
    func resetOrder() {
        currentStep = 0
        order = Order()
    }
}
[01/06, 22:31] Yaxye Axmed: import SwiftUI

struct WelcomeScreen: View {
    @Bindable var viewModel: OrderViewModel
    @State private var isAnimating = false
    
    var body: some View {
        ZStack {
            Color.hilibBackground.ignoresSafeArea()
            
            VStack(spacing: 24) {
                Spacer()
                
                // Logo with animation
                VStack(spacing: 12) {
                    Text("🥩")
                        .font(.system(size: 80))
                        .scaleEffect(isAnimating ? 1.0 : 0.5)
                        .opacity(isAnimating ? 1.0 : 0.3)
                    
                    Text("Hilib Delivery")
                        .font(.system(size: 32, weight: .bold, design: .default))
                        .foregroundColor(.hilibPrimary)
                        .opacity(isAnimating ? 1.0 : 0.0)
                }
                .animation(.easeInOut(duration: 0.8), value: isAnimating)
                
                // Welcome text in Somali
                VStack(spacing: 8) {
                    Text("Ku soo dhowow Hilib Delivery")
                        .font(.title2)
                        .fontWeight(.semibold)
                        .foregroundColor(.hilibText)
                    
                    Text("Hilib Tayaysan!")
                        .font(.title3)
                        .foregroundColor(.hilibPrimary)
                }
                .multilineTextAlignment(.center)
                .opacity(isAnimating ? 1.0 : 0.0)
                .animation(.easeInOut(duration: 0.8).delay(0.2), value: isAnimating)
                
                // Description
                Text("Soo iibintii tayaysan iyo gaarsiin degdeg ah. Hilib qalafsan lagu dhaafay guriga.")
                    .font(.body)
                    .foregroundColor(.hilibText)
                    .multilineTextAlignment(.center)
                    .padding(.horizontal)
                    .opacity(isAnimating ? 1.0 : 0.0)
                    .animation(.easeInOut(duration: 0.8).delay(0.4), value: isAnimating)
                
                // Features
                VStack(spacing: 12) {
                    FeatureRow(emoji: "🎯", text: "Hilib Fresh & Nadiif ah")
                    FeatureRow(emoji: "🚀", text: "Gaarsiin Degdeg ah")
                    FeatureRow(emoji: "💯", text: "Tayo & Aaminimo")
                }
                .padding(.vertical, 16)
                .opacity(isAnimating ? 1.0 : 0.0)
                .animation(.easeInOut(duration: 0.8).delay(0.6), value: isAnimating)
                
                Spacer()
                
                // Order Now Button
                Button(action: { viewModel.nextStep() }) {
                    HStack(spacing: 8) {
                        Image(systemName: "cart.fill")
                        Text("Dalbo Hadda")
                            .fontWeight(.semibold)
                    }
                    .frame(maxWidth: .infinity)
                    .padding(.vertical, 16)
                    .background(Color.hilibPrimary)
                    .foregroundColor(.white)
                    .cornerRadius(12)
                }
                .padding(.horizontal)
                .padding(.bottom, 32)
                .opacity(isAnimating ? 1.0 : 0.0)
                .animation(.easeInOut(duration: 0.8).delay(0.8), value: isAnimating)
            }
        }
        .onAppear {
            isAnimating = true
        }
    }
}

struct FeatureRow: View {
    let emoji: String
    let text: String
    
    var body: some View {
        HStack(spacing: 12) {
            Text(emoji)
                .font(.title2)
            Text(text)
                .font(.body)
                .foregroundColor(.hilibText)
            Spacer()
        }
        .padding(.vertical, 8)
        .padding(.horizontal, 16)
        .background(Color.hilibSecondary)
        .cornerRadius(8)
        .marginHorizontal(24)
    }
}

#Preview {
    WelcomeScreen(viewModel: OrderViewModel())
}
[01/06, 22:32] Yaxye Axmed: import SwiftUI

struct MeatSelectionScreen: View {
    @Bindable var viewModel: OrderViewModel
    let meats = Meat.samples
    
    var body: some View {
        ZStack {
            Color.hilibBackground.ignoresSafeArea()
            
            VStack(spacing: 0) {
                // Header
                VStack(alignment: .leading, spacing: 8) {
                    Text("Hilib Doorista")
                        .font(.title2)
                        .fontWeight(.bold)
                        .foregroundColor(.hilibText)
                    Text("Dooro hilib aad jeclaan karto")
                        .font(.caption)
                        .foregroundColor(.gray)
                }
                .frame(maxWidth: .infinity, alignment: .leading)
                .padding(.horizontal, 24)
                .padding(.vertical, 16)
                
                // Meat Grid
                ScrollView {
                    VStack(spacing: 16) {
                        ForEach(meats, id: \.id) { meat in
                            MeatCard(
                                meat: meat,
                                isSelected: viewModel.order.meatType?.id == meat.id,
                                onSelect: {
                                    viewModel.order.meatType = meat
                                }
                            )
                        }
                    }
                    .padding(.horizontal, 24)
                    .padding(.vertical, 16)
                }
                
                // Navigation Buttons
                HStack(spacing: 12) {
                    Button(action: { viewModel.previousStep() }) {
                        Text("Dib u cel")
                            .frame(maxWidth: .infinity)
                            .padding(.vertical, 12)
                            .background(Color.hilibSecondary)
                            .foregroundColor(.hilibPrimary)
                            .cornerRadius(8)
                    }
                    
                    Button(action: { viewModel.nextStep() }) {
                        Text("Wado")
                            .frame(maxWidth: .infinity)
                            .padding(.vertical, 12)
                            .background(viewModel.order.meatType != nil ? Color.hilibPrimary : Color.gray)
                            .foregroundColor(.white)
                            .cornerRadius(8)
                    }
                    .disabled(viewModel.order.meatType == nil)
                }
                .padding(.horizontal, 24)
                .padding(.bottom, 24)
            }
        }
    }
}

struct MeatCard: View {
    let meat: Meat
    let isSelected: Bool
    let onSelect: () -> Void
    
    var body: some View {
        Button(action: onSelect) {
            VStack(alignment: .leading, spacing: 12) {
                HStack(spacing: 16) {
                    Text(meat.emoji)
                        .font(.system(size: 48))
                    
                    VStack(alignment: .leading, spacing: 4) {
                        Text(meat.name)
                            .font(.headline)
                            .foregroundColor(.hilibText)
                        Text(meat.englishName)
                            .font(.caption)
                            .foregroundColor(.gray)
                        Text(meat.description)
                            .font(.caption)
                            .foregroundColor(.hilibText)
                            .lineLimit(2)
                    }
                    
                    Spacer()
                    
                    if isSelected {
                        Image(systemName: "checkmark.circle.fill")
                            .font(.title2)
                            .foregroundColor(.hilibAccent)
                    }
                }
                .padding(16)
                .background(Color.white)
                .cornerRadius(12)
                .shadow(color: Color.black.opacity(0.1), radius: 4, x: 0, y: 2)
                .overlay(
                    RoundedRectangle(cornerRadius: 12)
                        .stroke(isSelected ? Color.hilibAccent : Color.clear, lineWidth: 2)
                )
            }
        }
    }
}

#Preview {
    MeatSelectionScreen(viewModel: OrderViewModel())
}
[01/06, 22:32] Yaxye Axmed: import SwiftUI

struct WeightSelectionScreen: View {
    @Bindable var viewModel: OrderViewModel
    
    var body: some View {
        ZStack {
            Color.hilibBackground.ignoresSafeArea()
            
            VStack(spacing: 0) {
                // Header
                VStack(alignment: .leading, spacing: 8) {
                    Text("Miisaan Doorista")
                        .font(.title2)
                        .fontWeight(.bold)
                        .foregroundColor(.hilibText)
                    Text("Miisaan aad rabi karto (0.5kg - 50kg)")
                        .font(.caption)
                        .foregroundColor(.gray)
                }
                .frame(maxWidth: .infinity, alignment: .leading)
                .padding(.horizontal, 24)
                .padding(.vertical, 16)
                
                Spacer()
                
                // Weight Display
                VStack(spacing: 24) {
                    VStack(spacing: 8) {
                        Text("Miisaanka Dooratay")
                            .font(.caption)
                            .foregroundColor(.gray)
                        
                        Text("\(String(format: "%.1f", viewModel.order.weight)) kg")
                            .font(.system(size: 56, weight: .bold, design: .default))
                            .foregroundColor(.hilibPrimary)
                    }
                    
                    // Stepper
                    HStack(spacing: 16) {
                        Button(action: {
                            if viewModel.order.weight > 0.5 {
                                viewModel.order.weight -= 0.5
                                viewModel.calculatePrice()
                            }
                        }) {
                            Image(systemName: "minus.circle.fill")
                                .font(.system(size: 40))
                                .foregroundColor(.hilibPrimary)
                        }
                        
                        Spacer()
                        
                        Slider(value: $viewModel.order.weight, in: 0.5...50, step: 0.5)
                            .onChange(of: viewModel.order.weight) { _, _ in
                                viewModel.calculatePrice()
                            }
                        
                        Spacer()
                        
                        Button(action: {
                            if viewModel.order.weight < 50 {
                                viewModel.order.weight += 0.5
                                viewModel.calculatePrice()
                            }
                        }) {
                            Image(systemName: "plus.circle.fill")
                                .font(.system(size: 40))
                                .foregroundColor(.hilibPrimary)
                        }
                    }
                    .padding(.horizontal, 16)
                    
                    // Price Display
                    VStack(spacing: 4) {
                        Text("Lacagta")
                            .font(.caption)
                            .foregroundColor(.gray)
                        Text("$\(String(format: "%.2f", viewModel.order.totalPrice))")
                            .font(.title2)
                            .fontWeight(.semibold)
                            .foregroundColor(.hilibAccent)
                    }
                }
                .padding(.horizontal, 24)
                
                Spacer()
                
                // Navigation Buttons
                HStack(spacing: 12) {
                    Button(action: { viewModel.previousStep() }) {
                        Text("Dib u cel")
                            .frame(maxWidth: .infinity)
                            .padding(.vertical, 12)
                            .background(Color.hilibSecondary)
                            .foregroundColor(.hilibPrimary)
                            .cornerRadius(8)
                    }
                    
                    Button(action: { viewModel.nextStep() }) {
                        Text("Wado")
                            .frame(maxWidth: .infinity)
                            .padding(.vertical, 12)
                            .background(Color.hilibPrimary)
                            .foregroundColor(.white)
                            .cornerRadius(8)
                    }
                }
                .padding(.horizontal, 24)
                .padding(.bottom, 24)
            }
        }
        .onAppear {
            viewModel.calculatePrice()
        }
    }
}

#Preview {
    WeightSelectionScreen(viewModel: OrderViewModel())
}
[01/06, 22:33] Yaxye Axmed: import SwiftUI

struct DeliveryOptionsScreen: View {
    @Bindable var viewModel: OrderViewModel
    
    var body: some View {
        ZStack {
            Color.hilibBackground.ignoresSafeArea()
            
            VStack(spacing: 0) {
                // Header
                VStack(alignment: .leading, spacing: 8) {
                    Text("Geysiga Gaarsiin")
                        .font(.title2)
                        .fontWeight(.bold)
                        .foregroundColor(.hilibText)
                    Text("Dooro habka aad rabi karto")
                        .font(.caption)
                        .foregroundColor(.gray)
                }
                .frame(maxWidth: .infinity, alignment: .leading)
                .padding(.horizontal, 24)
                .padding(.vertical, 16)
                
                Spacer()
                
                // Delivery Options
                VStack(spacing: 16) {
                    DeliveryOptionCard(
                        icon: "🏠",
                        title: "Guriga Gaarsiin",
                        description: "Hilib wa lagaarin gurigaaga",
                        isSelected: viewModel.order.deliveryOption == .homeDelivery,
                        onSelect: {
                            viewModel.order.deliveryOption = .homeDelivery
                        }
                    )
                    
                    DeliveryOptionCard(
                        icon: "🏪",
                        title: "Pickup",
                        description: "Aad ka qaadi karaysaa xareedkeyga",
                        isSelected: viewModel.order.deliveryOption == .pickup,
                        onSelect: {
                            viewModel.order.deliveryOption = .pickup
                        }
                    )
                }
                .padding(.horizontal, 24)
                
                Spacer()
                
                // Navigation Buttons
                HStack(spacing: 12) {
                    Button(action: { viewModel.previousStep() }) {
                        Text("Dib u cel")
                            .frame(maxWidth: .infinity)
                            .padding(.vertical, 12)
                            .background(Color.hilibSecondary)
                            .foregroundColor(.hilibPrimary)
                            .cornerRadius(8)
                    }
                    
                    Button(action: { viewModel.nextStep() }) {
                        Text("Wado")
                            .frame(maxWidth: .infinity)
                            .padding(.vertical, 12)
                            .background(Color.hilibPrimary)
                            .foregroundColor(.white)
                            .cornerRadius(8)
                    }
                }
                .padding(.horizontal, 24)
                .padding(.bottom, 24)
            }
        }
    }
}

struct DeliveryOptionCard: View {
    let icon: String
    let title: String
    let description: String
    let isSelected: Bool
    let onSelect: () -> Void
    
    var body: some View {
        Button(action: onSelect) {
            VStack(alignment: .leading, spacing: 12) {
                HStack(spacing: 16) {
                    Text(icon)
                        .font(.system(size: 40))
                    
                    VStack(alignment: .leading, spacing: 4) {
                        Text(title)
                            .font(.headline)
                            .foregroundColor(.hilibText)
                        Text(description)
                            .font(.caption)
                            .foregroundColor(.gray)
                    }
                    
                    Spacer()
                    
                    if isSelected {
                        Image(systemName: "checkmark.circle.fill")
                            .font(.title2)
                            .foregroundColor(.hilibAccent)
                    } else {
                        Image(systemName: "circle")
                            .font(.title2)
                            .foregroundColor(.gray)
                    }
                }
                .padding(16)
                .background(Color.white)
                .cornerRadius(12)
                .shadow(color: Color.black.opacity(0.1), radius: 4, x: 0, y: 2)
                .overlay(
                    RoundedRectangle(cornerRadius: 12)
                        .stroke(isSelected ? Color.hilibAccent : Color.clear, lineWidth: 2)
                )
            }
        }
    }
}

#Preview {
    DeliveryOptionsScreen(viewModel: OrderViewModel())
}
[01/06, 22:33] Yaxye Axmed: import SwiftUI

struct UserInformationScreen: View {
    @Bindable var viewModel: OrderViewModel
    
    var body: some View {
        ZStack {
            Color.hilibBackground.ignoresSafeArea()
            
            VStack(spacing: 0) {
                // Header
                VStack(alignment: .leading, spacing: 8) {
                    Text("Xogaaga Isticmaalaha")
                        .font(.title2)
                        .fontWeight(.bold)
                        .foregroundColor(.hilibText)
                    Text("Fadlan buuxi xogaaga")
                        .font(.caption)
                        .foregroundColor(.gray)
                }
                .frame(maxWidth: .infinity, alignment: .leading)
                .padding(.horizontal, 24)
                .padding(.vertical, 16)
                
                ScrollView {
                    VStack(spacing: 16) {
                        // Full Name
                        VStack(alignment: .leading, spacing: 8) {
                            Text("Magacaaga")
                                .font(.caption)
                                .fontWeight(.semibold)
                                .foregroundColor(.hilibText)
                            TextField("Magacaa buuxi", text: $viewModel.order.userInfo.fullName)
                                .padding(.vertical, 12)
                                .padding(.horizontal, 12)
                                .background(Color.white)
                                .cornerRadius(8)
                                .overlay(
                                    RoundedRectangle(cornerRadius: 8)
                                        .stroke(Color.hilibSecondary, lineWidth: 1)
                                )
                        }
                        
                        // Phone Number
                        VStack(alignment: .leading, spacing: 8) {
                            Text("Lambarka Taleefanka")
                                .font(.caption)
                                .fontWeight(.semibold)
                                .foregroundColor(.hilibText)
                            TextField("+252 6XX XXXXXX", text: $viewModel.order.userInfo.phoneNumber)
                                .keyboardType(.phonePad)
                                .padding(.vertical, 12)
                                .padding(.horizontal, 12)
                                .background(Color.white)
                                .cornerRadius(8)
                                .overlay(
                                    RoundedRectangle(cornerRadius: 8)
                                        .stroke(Color.hilibSecondary, lineWidth: 1)
                                )
                        }
                        
                        // Address (conditional)
                        if viewModel.order.deliveryOption == .homeDelivery {
                            VStack(alignment: .leading, spacing: 8) {
                                Text("Adiga Ku Yaal")
                                    .font(.caption)
                                    .fontWeight(.semibold)
                                    .foregroundColor(.hilibText)
                                TextField("Alaaga buuxi", text: $viewModel.order.userInfo.address)
                                    .padding(.vertical, 12)
                                    .padding(.horizontal, 12)
                                    .background(Color.white)
                                    .cornerRadius(8)
                                    .overlay(
                                        RoundedRectangle(cornerRadius: 8)
                                            .stroke(Color.hilibSecondary, lineWidth: 1)
                                    )
                            }
                        }
                    }
                    .padding(.horizontal, 24)
                    .padding(.vertical, 16)
                }
                
                Spacer()
                
                // Navigation Buttons
                HStack(spacing: 12) {
                    Button(action: { viewModel.previousStep() }) {
                        Text("Dib u cel")
                            .frame(maxWidth: .infinity)
                            .padding(.vertical, 12)
                            .background(Color.hilibSecondary)
                            .foregroundColor(.hilibPrimary)
                            .cornerRadius(8)
                    }
                    
                    Button(action: { viewModel.nextStep() }) {
                        Text("Wado")
                            .frame(maxWidth: .infinity)
                            .padding(.vertical, 12)
                            .background(viewModel.order.userInfo.isValid ? Color.hilibPrimary : Color.gray)
                            .foregroundColor(.white)
                            .cornerRadius(8)
                    }
                    .disabled(!viewModel.order.userInfo.isValid)
                }
                .padding(.horizontal, 24)
                .padding(.bottom, 24)
            }
        }
    }
}

#Preview {
    UserInformationScreen(viewModel: OrderViewModel())
}
[01/06, 22:34] Yaxye Axmed: import SwiftUI

struct PaymentMethodScreen: View {
    @Bindable var viewModel: OrderViewModel
    
    var body: some View {
        ZStack {
            Color.hilibBackground.ignoresSafeArea()
            
            VStack(spacing: 0) {
                // Header
                VStack(alignment: .leading, spacing: 8) {
                    Text("Habka Lacagta")
                        .font(.title2)
                        .fontWeight(.bold)
                        .foregroundColor(.hilibText)
                    Text("Dooro habka lacagta aad rabi karto")
                        .font(.caption)
                        .foregroundColor(.gray)
                }
                .frame(maxWidth: .infinity, alignment: .leading)
                .padding(.horizontal, 24)
                .padding(.vertical, 16)
                
                Spacer()
                
                // Payment Methods
                VStack(spacing: 16) {
                    PaymentMethodCard(
                        icon: "💵",
                        title: "Cash",
                        description: "Lacag geysiga gaarsiin ee fukahaagu",
                        isSelected: viewModel.order.paymentMethod == .cash,
                        onSelect: {
                            viewModel.order.paymentMethod = .cash
                        }
                    )
                    
                    PaymentMethodCard(
                        icon: "💳",
                        title: "Card Payment",
                        description: "Bixin kaararka aadka leh",
                        isSelected: viewModel.order.paymentMethod == .card,
                        onSelect: {
                            viewModel.order.paymentMethod = .card
                        }
                    )
                }
                .padding(.horizontal, 24)
                
                Spacer()
                
                // Navigation Buttons
                HStack(spacing: 12) {
                    Button(action: { viewModel.previousStep() }) {
                        Text("Dib u cel")
                            .frame(maxWidth: .infinity)
                            .padding(.vertical, 12)
                            .background(Color.hilibSecondary)
                            .foregroundColor(.hilibPrimary)
                            .cornerRadius(8)
                    }
                    
                    Button(action: { viewModel.nextStep() }) {
                        Text("Wado")
                            .frame(maxWidth: .infinity)
                            .padding(.vertical, 12)
                            .background(Color.hilibPrimary)
                            .foregroundColor(.white)
                            .cornerRadius(8)
                    }
                }
                .padding(.horizontal, 24)
                .padding(.bottom, 24)
            }
        }
    }
}

struct PaymentMethodCard: View {
    let icon: String
    let title: String
    let description: String
    let isSelected: Bool
    let onSelect: () -> Void
    
    var body: some View {
        Button(action: onSelect) {
            VStack(alignment: .leading, spacing: 12) {
                HStack(spacing: 16) {
                    Text(icon)
                        .font(.system(size: 36))
                    
                    VStack(alignment: .leading, spacing: 4) {
                        Text(title)
                            .font(.headline)
                            .foregroundColor(.hilibText)
                        Text(description)
                            .font(.caption)
                            .foregroundColor(.gray)
                    }
                    
                    Spacer()
                    
                    if isSelected {
                        Image(systemName: "checkmark.circle.fill")
                            .font(.title2)
                            .foregroundColor(.hilibAccent)
                    } else {
                        Image(systemName: "circle")
                            .font(.title2)
                            .foregroundColor(.gray)
                    }
                }
                .padding(16)
                .background(Color.white)
                .cornerRadius(12)
                .shadow(color: Color.black.opacity(0.1), radius: 4, x: 0, y: 2)
                .overlay(
                    RoundedRectangle(cornerRadius: 12)
                        .stroke(isSelected ? Color.hilibAccent : Color.clear, lineWidth: 2)
                )
            }
        }
    }
}

#Preview {
    PaymentMethodScreen(viewModel: OrderViewModel())
}
[01/06, 22:34] Yaxye Axmed: import SwiftUI

struct OrderSummaryScreen: View {
    @Bindable var viewModel: OrderViewModel
    
    var body: some View {
        ZStack {
            Color.hilibBackground.ignoresSafeArea()
            
            VStack(spacing: 0) {
                // Header
                VStack(alignment: .leading, spacing: 8) {
                    Text("Iska Dhaaf Dalabka")
                        .font(.title2)
                        .fontWeight(.bold)
                        .foregroundColor(.hilibText)
                    Text("Xadhaafso xogaaga dalabka")
                        .font(.caption)
                        .foregroundColor(.gray)
                }
                .frame(maxWidth: .infinity, alignment: .leading)
                .padding(.horizontal, 24)
                .padding(.vertical, 16)
                
                ScrollView {
                    VStack(spacing: 16) {
                        // Meat Information
                        SummaryCard(
                            icon: "🥩",
                            title: "Hilib",
                            items: [
                                ("Nooca:", viewModel.order.meatType?.name ?? "N/A"),
                                ("Miisaan:", "\(String(format: "%.1f", viewModel.order.weight)) kg")
                            ]
                        )
                        
                        // Delivery Information
                        SummaryCard(
                            icon: viewModel.order.deliveryOption == .homeDelivery ? "🏠" : "🏪",
                            title: "Gaarsiin",
                            items: [
                                ("Habka:", viewModel.order.deliveryOption.rawValue)
                            ]
                        )
                        
                        // User Information
                        SummaryCard(
                            icon: "👤",
                            title: "Isticmaalaha",
                            items: [
                                ("Magaca:", viewModel.order.userInfo.fullName),
                                ("Taleefan:", viewModel.order.userInfo.phoneNumber),
                                ("Adiga:", viewModel.order.userInfo.address.isEmpty ? "Pickup" : viewModel.order.userInfo.address)
                            ]
                        )
                        
                        // Payment Information
                        SummaryCard(
                            icon: viewModel.order.paymentMethod == .cash ? "💵" : "💳",
                            title: "Lacag",
                            items: [
                                ("Habka:", viewModel.order.paymentMethod.rawValue)
                            ]
                        )
                        
                        // Total Price
                        VStack(spacing: 8) {
                            HStack {
                                Text("Lacagta Guud Ah")
                                    .font(.headline)
                                    .foregroundColor(.hilibText)
                                Spacer()
                                Text("$\(String(format: "%.2f", viewModel.order.totalPrice))")
                                    .font(.title2)
                                    .fontWeight(.bold)
                                    .foregroundColor(.hilibAccent)
                            }
                            .padding(16)
                            .background(Color.hilibSecondary)
                            .cornerRadius(12)
                        }
                        .padding(.top, 8)
                    }
                    .padding(.horizontal, 24)
                    .padding(.vertical, 16)
                }
                
                Spacer()
                
                // Navigation Buttons
                HStack(spacing: 12) {
                    Button(action: { viewModel.previousStep() }) {
                        Text("Dib u cel")
                            .frame(maxWidth: .infinity)
                            .padding(.vertical, 12)
                            .background(Color.hilibSecondary)
                            .foregroundColor(.hilibPrimary)
                            .cornerRadius(8)
                    }
                    
                    Button(action: { viewModel.nextStep() }) {
                        Text("Ansax Dalabka")
                            .frame(maxWidth: .infinity)
                            .padding(.vertical, 12)
                            .background(Color.hilibPrimary)
                            .foregroundColor(.white)
                            .cornerRadius(8)
                    }
                }
                .padding(.horizontal, 24)
                .padding(.bottom, 24)
            }
        }
    }
}

struct SummaryCard: View {
    let icon: String
    let title: String
    let items: [(String, String)]
    
    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            HStack(spacing: 12) {
                Text(icon)
                    .font(.title2)
                Text(title)
                    .font(.headline)
                    .foregroundColor(.hilibText)
                Spacer()
            }
            
            VStack(alignment: .leading, spacing: 8) {
                ForEach(items, id: \.0) { label, value in
                    HStack {
                        Text(label)
                            .font(.caption)
                            .foregroundColor(.gray)
                        Spacer()
                        Text(value)
                            .font(.caption)
                            .fontWeight(.semibold)
                            .foregroundColor(.hilibText)
                    }
                }
            }
        }
        .padding(16)
        .background(Color.white)
        .cornerRadius(12)
        .shadow(color: Color.black.opacity(0.1), radius: 4, x: 0, y: 2)
    }
}

#Preview {
    OrderSummaryScreen(viewModel: OrderViewModel())
}
[01/06, 22:34] Yaxye Axmed: import SwiftUI

struct OrderConfirmationScreen: View {
    @Bindable var viewModel: OrderViewModel
    @State private var isAnimating = false
    
    var body: some View {
        ZStack {
            Color.hilibBackground.ignoresSafeArea()
            
            VStack(spacing: 24) {
                Spacer()
                
                // Celebration Animation
                VStack(spacing: 12) {
                    Text("🎉")
                        .font(.system(size: 80))
                        .scaleEffect(isAnimating ? 1.2 : 0.5)
                        .rotationEffect(.degrees(isAnimating ? 360 : 0))
                    
                    Text("✅")
                        .font(.system(size: 60))
                        .scaleEffect(isAnimating ? 1.0 : 0.0)
                        .opacity(isAnimating ? 1.0 : 0.0)
                }
                .animation(.easeInOut(duration: 0.8), value: isAnimating)
                
                // Success Message
                VStack(spacing: 12) {
                    Text("Mahadsanid!")
                        .font(.title)
                        .fontWeight(.bold)
                        .foregroundColor(.hilibPrimary)
                        .opacity(isAnimating ? 1.0 : 0.0)
                        .animation(.easeInOut(duration: 0.8).delay(0.3), value: isAnimating)
                    
                    Text("Dalabkaaga waa la helay")
                        .font(.headline)
                        .foregroundColor(.hilibText)
                        .opacity(isAnimating ? 1.0 : 0.0)
                        .animation(.easeInOut(duration: 0.8).delay(0.4), value: isAnimating)
                }
                .multilineTextAlignment(.center)
                
                // Order Details
                VStack(spacing: 12) {
                    VStack(spacing: 8) {
                        Text("Lambarka Dalabka")
                            .font(.caption)
                            .foregroundColor(.gray)
                        Text("#\(Int.random(in: 100000...999999))")
                            .font(.title2)
                            .fontWeight(.bold)
                            .foregroundColor(.hilibPrimary)
                    }
                    .padding(16)
                    .background(Color.hilibSecondary)
                    .cornerRadius(12)
                    .frame(maxWidth: .infinity)
                    
                    VStack(spacing: 8) {
                        Text("Wakhta Gaarsiin")
                            .font(.caption)
                            .foregroundColor(.gray)
                        Text("30-45 daqiqa")
                            .font(.body)
                            .fontWeight(.semibold)
                            .foregroundColor(.hilibText)
                    }
                    .padding(16)
                    .background(Color.white)
                    .cornerRadius(12)
                    .frame(maxWidth: .infinity)
                    .shadow(color: Color.black.opacity(0.1), radius: 4, x: 0, y: 2)
                }
                .padding(.horizontal, 24)
                .opacity(isAnimating ? 1.0 : 0.0)
                .animation(.easeInOut(duration: 0.8).delay(0.5), value: isAnimating)
                
                // Celebratory Emojis
                HStack(spacing: 8) {
                    Text("🥳")
                    Text("🎊")
                    Text("🍖")
                    Text("🚀")
                }
                .font(.system(size: 32))
                .opacity(isAnimating ? 1.0 : 0.0)
                .animation(.easeInOut(duration: 0.8).delay(0.6), value: isAnimating)
                
                Spacer()
                
                // Return to Home Button
                Button(action: {
                    viewModel.resetOrder()
                }) {
                    Text("Magaalooyinka Hore")
                        .frame(maxWidth: .infinity)
                        .padding(.vertical, 16)
                        .background(Color.hilibPrimary)
                        .foregroundColor(.white)
                        .cornerRadius(12)
                        .fontWeight(.semibold)
                }
                .padding(.horizontal, 24)
                .padding(.bottom, 32)
                .opacity(isAnimating ? 1.0 : 0.0)
                .animation(.easeInOut(duration: 0.8).delay(0.8), value: isAnimating)
            }
        }
        .onAppear {
            isAnimating = true
        }
    }
}

#Preview {
    OrderConfirmationScreen(viewModel: OrderViewModel())
}
[01/06, 22:35] Yaxye Axmed: import SwiftUI

struct ContentView: View {
    @State private var viewModel = OrderViewModel()
    
    var body: some View {
        ZStack {
            Group {
                switch viewModel.currentStep {
                case 0:
                    WelcomeScreen(viewModel: viewModel)
                case 1:
                    MeatSelectionScreen(viewModel: viewModel)
                case 2:
                    WeightSelectionScreen(viewModel: viewModel)
                case 3:
                    DeliveryOptionsScreen(viewModel: viewModel)
                case 4:
                    UserInformationScreen(viewModel: viewModel)
                case 5:
                    PaymentMethodScreen(viewModel: viewModel)
                case 6:
                    OrderSummaryScreen(viewModel: viewModel)
                case 7:
                    OrderConfirmationScreen(viewModel: viewModel)
                default:
                    WelcomeScreen(viewModel: viewModel)
                }
            }
            .transition(.asymmetric(insertion: .move(edge: .trailing), removal: .move(edge: .leading)))
        }
    }
}

#Preview {
    ContentView()
}
[01/06, 22:35] Yaxye Axmed: import SwiftUI

@main
struct HilibDeliveryApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
