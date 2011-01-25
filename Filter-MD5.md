=head5 MD5 Filter

Convert to MD5 sum.

    md5_hex => sub {
        require Digest::MD5;
        
        return [1, Digest::MD5::md5_hex($_[0])];
    },
