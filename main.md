1. Phân tích Input & OutputInput (Dữ liệu đầu vào):userId: Định danh người dùng đang ngồi máy.foodId: Định danh món ăn (ví dụ: "Mì xào bò").quantity: Số lượng muốn đặt.Output (Kết quả mong đợi):Thành công: Thông báo đặt món thành công, số dư tài khoản và số lượng kho được cập nhật.Thất bại: Thông báo lỗi cụ thể (Hết hàng / Không đủ tiền / Lỗi hệ thống).2. Thiết kế Kiến trúc (Loose Coupling)Để đảm bảo tính lỏng lẻo, chúng ta sử dụng Interface cho các Repository. OrderFoodService sẽ chỉ phụ thuộc vào Interface, không phụ thuộc vào class thực thi cụ thể (như SQL hay NoSQL).Các thành phần chính:InventoryRepository (Interface): Quản lý kho hàng.UserAccountRepository (Interface): Quản lý số dư tài khoản hội viên.OrderFoodService (Class): Chứa logic nghiệp vụ chính, sử dụng Constructor Injection để nhận các Repository.3. Quy trình xử lý logic (Algorithm Steps)Quy trình được thực hiện theo các bước tuần tự (Check -> Action):Bước 1: Tiếp nhận yêu cầu từ máy trạm (ID người dùng, ID món, số lượng).Bước 2: Gọi InventoryRepository để kiểm tra tồn kho của món ăn.Nếu số lượng tồn kho < số lượng đặt: Trả về lỗi "Sản phẩm đã hết hàng hoặc không đủ số lượng".Bước 3: Lấy đơn giá món ăn và tính tổng tiền: $Total = Price \times Quantity$.Bước 4: Gọi UserAccountRepository kiểm tra số dư của userId.Nếu số dư < tổng tiền: Trả về lỗi "Số dư tài khoản không đủ".Bước 5 (Thực thi):Trừ số lượng trong kho thông qua InventoryRepository.Trừ tiền trong tài khoản thông qua UserAccountRepository.Bước 6: Trả về kết quả thành công cho người dùng.4. Mã nguồn minh họa (Java/Spring Style)Đây là cách thiết kế sử dụng DI để tiêm các phụ thuộc:Java// 1. Định nghĩa Interface để đảm bảo Loose Coupling
interface InventoryRepository {
    int getStock(String foodId);
    void updateStock(String foodId, int quantity);
    double getPrice(String foodId);
}

interface UserAccountRepository {
    double getBalance(String userId);
    void deductMoney(String userId, double amount);
}

// 2. Service xử lý nghiệp vụ chính
@Service
public class OrderFoodService {
    
    // Dependency Injection qua Constructor
    private final InventoryRepository inventoryRepo;
    private final UserAccountRepository userRepo;

    @Autowired
    public OrderFoodService(InventoryRepository inventoryRepo, UserAccountRepository userRepo) {
        this.inventoryRepo = inventoryRepo;
        this.userRepo = userRepo;
    }

    public void placeOrder(String userId, String foodId, int quantity) {
        // Bẫy dữ liệu 1: Kiểm tra kho
        int currentStock = inventoryRepo.getStock(foodId);
        if (currentStock < quantity) {
            throw new RuntimeException("Lỗi: Món " + foodId + " đã hết hàng!");
        }

        // Tính toán tài chính
        double price = inventoryRepo.getPrice(foodId);
        double totalCost = price * quantity;

        // Bẫy dữ liệu 2: Kiểm tra số dư
        double userBalance = userRepo.getBalance(userId);
        if (userBalance < totalCost) {
            throw new RuntimeException("Lỗi: Tài khoản không đủ tiền (Thiếu: " + (totalCost - userBalance) + ")");
        }

        // Thực hiện giao dịch (Nếu pass hết các bước trên)
        inventoryRepo.updateStock(foodId, currentStock - quantity);
        userRepo.deductMoney(userId, totalCost);

        System.out.println("Đặt hàng thành công! Chúc bạn chơi game vui vẻ.");
    }
}
5. Giải quyết "Bẫy dữ liệu"Xử lý hết hàng: Thay vì để chương trình gặp lỗi Runtime khi trừ kho âm, mình thực hiện Check-then-Act. Việc ném ra một Exception cụ thể giúp tầng UI (giao diện máy trạm) hiển thị thông báo đỏ cho khách hàng dễ hiểu.Xử lý âm tiền: Tương tự, việc kiểm tra số dư trước khi thực hiện giao dịch giúp bảo vệ hệ thống khỏi các lỗi thất thoát doanh thu của Cyber Center.Cách thiết kế này giúp bạn dễ dàng thay đổi DB (ví dụ từ MySQL sang MongoDB) chỉ bằng cách tạo class mới thực thi Repository Interface mà không cần sửa một dòng code nào trong OrderFoodService.