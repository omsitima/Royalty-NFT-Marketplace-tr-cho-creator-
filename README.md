# Royalty-NFT-Marketplace-tr-cho-creator-
Royalty NFT Marketplace (trả % cho creator)
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC721/IERC721.sol";

contract RoyaltyMarket {
    struct Listing {
        address seller;
        uint256 price;
        address creator;
        uint96 royalty; // basis points
    }

    mapping(address => mapping(uint256 => Listing)) public listings;

    function list(address nft, uint256 id, uint256 price, address creator, uint96 royalty) public {
        IERC721(nft).transferFrom(msg.sender, address(this), id);
        listings[nft][id] = Listing(msg.sender, price, creator, royalty);
    }

    function buy(address nft, uint256 id) public payable {
        Listing memory l = listings[nft][id];
        require(msg.value == l.price, "Wrong price");

        uint256 royaltyAmount = (msg.value * l.royalty) / 10000;
        payable(l.creator).transfer(royaltyAmount);
        payable(l.seller).transfer(msg.value - royaltyAmount);

        IERC721(nft).transferFrom(address(this), msg.sender, id);
        delete listings[nft][id];
    }
}
