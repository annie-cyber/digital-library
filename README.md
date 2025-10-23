# Decentralized Literary Exchange Platform

A blockchain-based platform for decentralized book trading, lending, and reading rewards built on the Stacks blockchain using Clarity smart contracts.

## Overview

BookChain creates a decentralized literary ecosystem where users can:
- Publish and sell books as digital assets
- Acquire books from other authors using platform credits
- Earn rewards for reading activities
- Redeem books for credits
- Reserve books for future use
- Share books with multiple readers
- Participate in a premium membership program

## Core Features

### 📚 Book Management
- **Publish Books**: Authors can list their books on the platform with custom pricing
- **Unpublish Books**: Remove books from marketplace listings
- **Acquire Books**: Purchase books from other authors using credits
- **Redeem Books**: Convert owned books back into platform credits

### 📖 Reading System
- **Begin Reading**: Check out books from your library
- **Finish Reading**: Return books and earn time-based rewards
- **Reserve Books**: Set aside books for future availability
- **Claim Reservations**: Retrieve reserved books after the reservation period

### 💎 Premium Features
- **Premium Membership**: Curator-granted special status with bonus credits
- **Rating System**: Build reputation through transactions
- **Book Sharing**: Distribute books to multiple readers simultaneously

## Platform Economics

### Credit System
- **Book Credit Value**: Default 100 credits per book
- **Credit Conversion Rate**: 90% conversion rate for redemptions
- **Platform Royalty**: 5% fee on all transactions
- **Reading Rewards**: Earn credits based on reading time (10 credits per 10,000 blocks)
- **Membership Stipend**: 50 credits bonus for premium members

### Key Parameters
- **Catalog Maximum**: Up to 1,000,000 books available
- **Reader Shelf Limit**: 10,000 books per user
- **Configurable rates**: All economic parameters adjustable by curator

## Smart Contract Functions

### Public Functions

#### For Authors
```clarity
(publish-books (copies uint) (price-per uint))
(unpublish-books (copies uint))
```

#### For Readers
```clarity
(acquire-books (author principal) (copies uint))
(redeem-for-credits (copies uint))
(begin-reading (copies uint))
(finish-reading (copies uint))
(reserve-books (copies uint) (blocks uint))
(claim-reserved-books)
(share-books (recipients (list 10 {reader: principal, copies: uint})))
```

#### For Curator (Admin)
```clarity
(modify-credit-value (value uint))
(modify-royalty (rate uint))
(modify-conversion (rate uint))
(modify-catalog-max (maximum uint))
(set-shelf-limit (limit uint))
(set-reading-reward (reward uint))
(set-membership-stipend (stipend uint))
(grant-membership (reader principal))
```

### Read-Only Functions
```clarity
(get-credit-value)
(get-platform-royalty)
(get-conversion-rate)
(get-reader-library (reader principal))
(get-reader-credits (reader principal))
(get-book-listing (author principal))
(get-shelf-limit)
(get-books-available)
(get-catalog-maximum)
(get-reading-status (reader principal))
(get-reserved-books (reader principal))
(get-reader-rating (reader principal))
(is-premium-member (reader principal))
```

## Error Codes

| Code | Error | Description |
|------|-------|-------------|
| u100 | restricted-access | Unauthorized curator action |
| u101 | book-unavailable | Insufficient books in library/listing |
| u102 | loan-failed | Lending operation failed |
| u103 | invalid-pricing | Price must be greater than zero |
| u104 | invalid-copies | Invalid quantity specified |
| u105 | royalty-error | Invalid royalty/rate percentage |
| u106 | redemption-failed | Insufficient curator credits |
| u107 | self-transaction | Cannot buy from yourself |
| u108 | shelf-overflow | Catalog capacity exceeded |
| u109 | collection-limit | New limit below current catalog |
| u110 | reading-in-progress | Reservation period not complete |
| u111 | membership-missing | Not a premium member |
| u112 | already-member | Already has premium membership |
| u113 | stipend-failed | Insufficient credits for reward |

## Usage Examples

### Publishing Books
```clarity
;; Publish 10 copies at 50 credits each
(contract-call? .bookchain publish-books u10 u50)
```

### Acquiring Books
```clarity
;; Buy 3 copies from an author
(contract-call? .bookchain acquire-books 'ST1AUTHOR... u3)
```

### Reading and Earning
```clarity
;; Check out 1 book
(contract-call? .bookchain begin-reading u1)

;; After reading, return it and earn rewards
(contract-call? .bookchain finish-reading u1)
```

### Sharing Books
```clarity
;; Share books with multiple readers
(contract-call? .bookchain share-books (list 
  {reader: 'ST1READER1..., copies: u2}
  {reader: 'ST1READER2..., copies: u3}
))
```

## Economic Model

### Transaction Flow
1. **Publishing**: Authors list books without upfront cost
2. **Acquisition**: Buyers pay price + 5% royalty
3. **Distribution**: Author receives payment, curator receives royalty
4. **Redemption**: Books converted back to credits (90% rate)
5. **Reading Rewards**: Time-based incentives funded by curator pool

### Sustainable Economy
- Platform royalties fund reading rewards and operations
- Credit conversion creates deflationary pressure
- Reading rewards incentivize engagement
- Premium memberships provide initial capital injection

## Deployment

1. Deploy the contract to Stacks blockchain
2. Initialize curator (deployer becomes library-curator)
3. Configure economic parameters as needed
4. Fund curator account with initial credits for rewards

## Security Considerations

- **Self-dealing prevention**: Users cannot buy from themselves
- **Balance checks**: All transfers verify sufficient balances
- **Curator controls**: Only curator can modify platform parameters
- **Integer overflow protection**: Built-in Clarity safeguards
- **Rate limiting**: Catalog maximum prevents spam

## Development Roadmap

- [ ] Multi-token support for different book genres
- [ ] Decentralized governance for parameter changes
- [ ] Lending system with time-bound loans
- [ ] Rating and review functionality
- [ ] Author royalty splits for collaborations
- [ ] Integration with existing digital book standards