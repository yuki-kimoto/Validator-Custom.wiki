=head1 Constraint Examples

=head2 At least one parameter must be not blank
    
    use Validator::Custom;
    
    my $vc = Validator::Custom->new;
    
    my $params = {
        "books-1" => 'aaa',
        "books-2" => 'bbb',
        "books-3" => ''
    };
    
    my $rule = [
        {at_least_one_book => qr/^books-\d+$/} => [
            'merge',
            'not_blank'
        ]
    ];
    
    foreach my $i (0 .. 2) {
        push @$rule, "books-$i" => [
            'any'
        ]
    }
    
    my $vresult = $vc->validate($data, $params);

This is a little tricky technique. C<merge> filter combine
C<books-0>, C<books-1>, and C<books-2>. and If the merged text
is C<not_blank>, At least one text is filled.

And It is good to add rule for C<books-0>, C<books-1>,
and C<books-2> usgin C<any> constraint. So you can get
data using C<data> method of result.

    my $data = $result->data;
