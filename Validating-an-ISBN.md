## A Tale of Two ISBN Flavors

There are two different lengths available for ISBN numbers (10 digit and 13 digit).  Each ISBN digit length has a distinct mathematical formula for validating the ISBN, and each ISBN type uses a check digit as the last digit. 

### Validating a 10 Digit ISBN

In order to validate a 10 Digit ISBN, you do the following:

1. Take the first number, multiply it by 10
2. Take the second number, multiply it by 9
3. Take the third number, multiply it by 8
4. Take the fourth number, multiply it by 7
5. Take the fifth number, multiply it by 6
6. Take the sixth number, multiply it by 5
7. Take the seventh number, multiply it by 4
8. Take the eighth number, multiply it by 3
9. Take the ninth number, multiply it by 2
10. Take the tenth number, multiply it by 1
11. If the tenth number is 'X', use the number 10
12. Sum the multiples together
13. Divide the sum by 11

If the remainder is zero, then the ISBN is valid.  If the remainder is not zero, the ISBN is not valid.

Lua code example:

```
if is_10long and not is_13long then
	local sum = 0;
	local sum_string = "";
	for i = 1, 10 do
		sum = sum + (11 - i) * (tonumber(isbn:sub(i, i)) or 10);
		sum_string = sum_string .. tostring((11 - i) * (tonumber(isbn:sub(i, i)) or 10)) .. "+";
	end
	
	local remainder = sum % 11;
	
	if remainder == 0 then
	LogDebug("ISBN Validator > The 10ISBN sum is: " .. sum_string:sub(1, -2) .. "=" .. sum .. ". The remainder when " .. sum .. "/11 = " .. remainder);		
	LogDebug("ISBN Validator > The 10 digit ISBN: " .. isbn .. " is Valid.");
	return true
	end
	if remainder ~= 0 then
	LogDebug("ISBN Validator > The 10ISBN sum is: " .. sum_string:sub(1, -2) .. "=" .. sum .. ". The remainder when " .. sum .. "/11 = " .. remainder);		
	LogDebug("ISBN Validator > The 10 digit ISBN: " .. isbn .. " is Not Valid.");
	ExecuteCommand("AddNote",{transactionNumber, "ISBN Validator > The 10 digit ISBN: " .. isbn .. " is Not Valid."});
	return false
	end	
end
```

### Validating a 13 Digit ISBN

1. Take the first number, multiply it by 1
2. Take the second number, multiply it by 3
3. Take the third number, multiply it by 1
4. Take the fourth number, multiply it by 3
5. Take the fifth number, multiply it by 1
6. Take the sixth number, multiply it by 3
7. Take the seventh number, multiply it by 1
8. Take the eighth number, multiply it by 3
9. Take the ninth number, multiply it by 1
9. Take the tenth number, multiply it by 3
10. Take the eleventh number, multiply it by 1
11. Take the twelfth number, multiply it by 3
12. Take the thirteen number, multiply it by 1
13. If the thirteen number is 'X', use the number 10
14. Sum the multiples together
15. Divide the sum by 10

If the remainder is zero, then the ISBN is valid.  If the remainder is not zero, the ISBN is not valid.

Lua code example:

```
if is_13long then

	--Multiply each of digits by 1 or 3, alternating as you move from left to right, and sum the results.
	--Divide the sum by 10.  The remainder should be 0
	
	local aa = isbn:sub(1, 1);
	local bb = isbn:sub(2, 2) * 3;
	local cc = isbn:sub(3, 3);
	local dd = isbn:sub(4, 4) * 3;
	local ee = isbn:sub(5, 5);
	local ff = isbn:sub(6, 6) * 3;
	local gg = isbn:sub(7, 7);
	local hh = isbn:sub(8, 8) * 3;
	local ii = isbn:sub(9, 9);
	local jj = isbn:sub(10, 10) * 3;
	local kk = isbn:sub(11, 11);
	local mm = isbn:sub(12, 12) * 3;
	local lastdigit = isbn:sub(13, 13);
	
	if lastdigit == "x" or lastdigit == "X" then
		lastdigit = 10;
	end
		
	local sum = aa + bb + cc + dd + ee + ff + gg + hh + ii + jj + kk + mm + lastdigit;
	local remainder = sum % 10;
	
	LogDebug("ISBN Validator > The 13ISBN sum is: " .. tostring(aa) .. "+" .. tostring(bb) .. "+" .. tostring(cc) .. "+" .. tostring(dd) .. "+" .. tostring(ee) .. "+" .. tostring(ff) .. "+" .. tostring(gg) .. "+" .. tostring(hh) .. "+" .. tostring(ii) .. "+" .. tostring(jj) .. "+" .. tostring(kk) .. "+" .. tostring(mm) .. "+" .. tostring(lastdigit) .. "=" .. tostring(sum) .. ". The remainder when " .. sum .. "/10 = " .. remainder);
	
	if remainder == 0 then
		LogDebug("ISBN Validator > The 13 digit ISBN: " .. isbn .. " is valid!");
		return true
	end
	if remainder ~= 0 then
		LogDebug("ISBN Validator > The 13 digit ISBN: " .. isbn .. " is NOT VALID!!");
		ExecuteCommand("AddNote",{transactionNumber, "ISBN Validator > The 13 digit ISBN: " .. isbn .. " is NOT VALID!!"});
		return false
	end	
end
```