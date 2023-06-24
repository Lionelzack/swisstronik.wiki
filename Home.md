Welcome to the swisstronik wiki!

https://sepolia.etherscan.io/verifyContract-solc?a=0x5aead031e04010e22618b12384a7ed0a878afa00&c=v0.8.18%2bcommit.87f61d96&lictype=1

// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract Register {
    string public github;
    address public owner;
    
    struct Referral {
        address referralAddress;
        string referralString;
    }
    
    Referral[] public referrals;
    
    constructor() {
        github = "Lionelzack";
        owner = 0xEFDAF8280d1362b677aE382143B85A6F355D17f9;
    }
    
    function addReferral(address _referralAddress, string memory _referralString) external {
        require(msg.sender == owner, "Only the owner can add referrals.");
        referrals.push(Referral(_referralAddress, _referralString));
    }
    
    function totalReferrals() public view returns (uint256) {
        return referrals.length;
    }
}
