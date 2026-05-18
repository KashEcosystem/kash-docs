# Tài liệu kỹ thuật

KASH là token ERC-20 được triển khai trên Optimism. Tài liệu kỹ thuật này mô tả kiến trúc Layer 2, cơ chế zero-tax, luồng thanh toán Kash Pay và thông số smart contract cốt lõi.

## Kiến trúc Optimism Layer 2

KASH lựa chọn Optimism để tối ưu phí giao dịch và tốc độ xác nhận cho các trường hợp thanh toán. Optimistic Rollups giúp dự án kế thừa mô hình bảo mật từ Ethereum, đồng thời phù hợp hơn với khối lượng giao dịch nhỏ và thường xuyên trong thương mại.

## Cơ chế zero-tax

Smart contract của KASH được thiết kế với thuế giao dịch 0%. Mục tiêu là đảm bảo khi người dùng thanh toán 100 KASH, người nhận nhận đủ 100 KASH trước mọi khoản phí mạng lưới bên ngoài smart contract.

## Luồng Kash Payment Gateway

1. Merchant tạo yêu cầu thanh toán bằng KASH.
2. Người dùng quét mã QR hoặc mở liên kết thanh toán.
3. Ví người dùng ký giao dịch trên Optimism.
4. Hệ thống xác nhận giao dịch on-chain.
5. API trả phản hồi cho website, POS hoặc hệ thống quản lý đơn hàng.
6. Merchant có thể giữ KASH hoặc dùng auto-swap sang stablecoin nếu tính năng đã được triển khai.

## Smart contract mẫu

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.33;

contract Kash is ERC20, ERC20Burnable, Ownable {
    uint256 public constant MAX_SUPPLY = 52_000_000 ether;

    uint256 public maxLimit = 104_000 ether;

    bool public tradingOpen;
    bool public limitsActive = true;

    constructor() ERC20("Kash", "KASH") Ownable(msg.sender) {
        _mint(msg.sender, MAX_SUPPLY);
    }

    function startTrading() external onlyOwner {
        tradingOpen = true;
    }
}
```

## Ghi chú bảo mật

Đoạn code trên là bản mô tả rút gọn và chưa phải hợp đồng hoàn chỉnh để triển khai production. Logic giới hạn ví, giới hạn giao dịch, blacklist, quyền owner, khả năng burn, upgrade policy và kiểm toán cần được công bố chi tiết trước khi khuyến nghị người dùng tương tác với contract.

## Các trang cần bổ sung

- Contract addresses.
- ABI và verified source.
- Events and errors.
- API authentication.
- SDK installation.
- Integration examples.
- Rate limits.
- Audit reports.
