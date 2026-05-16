# Fix for Stuck "Connecting..." Button in Web3Modal + Wagmi

If you're using Web3Modal v5 with Wagmi and your "Connect Wallet" button gets stuck on "Connecting..." after users cancel WalletConnect, this is for you.

## The Problem

Your button shows "Connecting..." when the user clicks it. Good. But when they hit back or close the WalletConnect QR code without connecting, the button stays stuck on "Connecting..." forever. The only fix is reloading the page.

This happens because Wagmi's `isConnecting` state doesn't reset when the modal closes. From Wagmi's perspective, the connection attempt is still pending—it doesn't know if the user canceled or if the wallet is just slow to respond.

## The Fix

Stop relying on Wagmi's `isConnecting` for your UI. Track your own connection state using `useState` and reset it when Web3Modal closes.

Here's what changed:

**Before:**
```tsx
const { isConnecting } = useAccount();
const isLoading = isConnecting;

return (
  <button disabled={isLoading}>
    {isConnecting ? 'Connecting...' : 'Connect Wallet'}
  </button>
);
```

**After:**
```tsx
const { isConnecting } = useAccount(); // Still here, but we ignore it for UI
const { open: modalOpen } = useWeb3ModalState(); // Track modal state
const [isAttemptingConnection, setIsAttemptingConnection] = useState(false);

// Reset when modal closes without connection
useEffect(() => {
  if (!modalOpen && !isConnected && isAttemptingConnection) {
    setIsAttemptingConnection(false);
  }
}, [modalOpen, isConnected, isAttemptingConnection]);

const isLoading = isAttemptingConnection; // Use our state, not Wagmi's

return (
  <button disabled={isLoading}>
    {isAttemptingConnection ? 'Connecting...' : 'Connect Wallet'}
  </button>
);
```

## Why This Works

Web3Modal's `useWeb3ModalState` hook tells you when the modal is open or closed. When it closes and the user still isn't connected, you know they canceled. Reset your state immediately.

Wagmi's `isConnecting` might stay true for a while (or forever), but your UI doesn't care anymore. You're in control.

## Installation

This isn't a package—just copy the component. It's 120 lines including comments.

**Requirements:**
- React 18+
- Wagmi v2
- @web3modal/wagmi v5

## Usage

1. Copy `WalletConnection.tsx` into your project
2. Import and use it:

```tsx
import { WalletConnection } from './components/WalletConnection';

function App() {
  return <WalletConnection />;
}
```

That's it. The button will reset properly when users cancel.

## Tested On

This fix is running in production on:
- [apechainraffles.io](https://apechainraffles.io)
- [web3raffles.io](https://web3raffles.io)

341+ wallet connections and counting. Works with MetaMask, WalletConnect, Trust Wallet, Rainbow, and Coinbase Wallet.

## The Pattern

The lesson here: don't blindly trust library state for your UI. Libraries handle the logic (connecting to wallets, managing RPC calls, etc.), but you control the user experience.

If a library's state gets stuck, track your own. Use hooks like `useWeb3ModalState` to detect user actions (modal closing) and reset accordingly.

## Files

- `WalletConnection.tsx` - The component with the fix
- `WalletConnection.test.tsx` - Tests showing it works (5/5 passing)

## License

MIT. Use it however you want.

## Author

Built by [Keith Vose](https://github.com/KeithMV) while debugging production issues on a live Web3 raffle platform.

If this saved you some time, star the repo. If you found a better way to solve it, open an issue—I'd love to see it.
