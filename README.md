# Lab 3-3 — SpeedRun Ethereum Challenges

Tổng hợp 6 challenge trong workspace, các link dùng khi submit trên SpeedRunEthereum và kết quả kiểm thử Hardhat.

## Bảng link nộp và minh chứng

| Challenge | App đã deploy (Vercel) | Contract Sepolia (Etherscan) | Kiểm thử | Minh chứng |
|---|---|---|---:|---|
| Crowdfunding | [challenge-crowdfunding-taupe.vercel.app](https://challenge-crowdfunding-taupe.vercel.app) | [CrowdFund](https://sepolia.etherscan.io/address/0x280a75cf784f362b21c008083fa795b473c5c173) | **13 passing** | [`CrowdFund.ts`](./challenge-crowdfunding/packages/hardhat/test/CrowdFund.ts) |
| DEX | [challenge-dex-kappa.vercel.app](https://challenge-dex-kappa.vercel.app) | [DEX](https://sepolia.etherscan.io/address/0xf03a19c01633cbdce5c353f24b3f4d9503566fa7) | **12 passing** | [`DEX.ts`](./challenge-dex/packages/hardhat/test/DEX.ts) |
| Dice Game | [challenge-dice-game-neon.vercel.app](https://challenge-dice-game-neon.vercel.app) | [RiggedRoll](https://sepolia.etherscan.io/address/0xc744b23c34a2a5f44bcb02e136e427dcd68a4f70) | **8 passing** | [`RiggedRoll.ts`](./challenge-dice-game/packages/hardhat/test/RiggedRoll.ts) |
| Oracles | [challenge-oracles.vercel.app](https://challenge-oracles.vercel.app) | [OptimisticOracle](https://sepolia.etherscan.io/address/0xe31f1f42c24bc0d79dbf52d354f4af4f21a8f588) | **81 passing** | [`OptimisticOracle.ts`](./challenge-oracles/packages/hardhat/test/OptimisticOracle.ts), [`StakingOracle.ts`](./challenge-oracles/packages/hardhat/test/StakingOracle.ts), [`WhitelistOracle.ts`](./challenge-oracles/packages/hardhat/test/WhitelistOracle.ts) |
| Token Vendor | [challenge-token-vendor-phi-two.vercel.app](https://challenge-token-vendor-phi-two.vercel.app) | [Vendor](https://sepolia.etherscan.io/address/0x5babf95b7a8f1173315a7166c0d49cecef9dced2) | **13 passing** | [`Vendor.ts`](./challenge-token-vendor/packages/hardhat/test/Vendor.ts) |
| Tokenization | [nextjs-smoky-eight-88.vercel.app](https://nextjs-smoky-eight-88.vercel.app) | [YourCollectible](https://sepolia.etherscan.io/address/0xaedb48029bbfc5266ed478ec70ff04f47740468c) | **3 passing** | [`YourCollectible.ts`](./challenge-tokenization/packages/hardhat/test/YourCollectible.ts) |
| **Tổng cộng** |  |  | **130 passing** |  |

## Cách chạy lại kiểm thử

Chạy từ thư mục gốc của từng challenge:

```powershell
yarn.cmd test
```

Kết quả trên là kiểm thử local bằng Hardhat; đây không phải kết quả chấm chính thức hay xác nhận đã submit thành công trên SpeedRunEthereum. Các link contract lấy từ deployment artifacts của Sepolia. Cần kiểm tra trạng thái verify trực tiếp trên Etherscan trước khi submit.

```powershell
yarn.cmd verify --network sepolia
```