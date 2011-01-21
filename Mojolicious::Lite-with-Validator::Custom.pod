=head1 Mojolicious::Lite with Validator::Custom

=head2 with Mojolicious::Lite and AJAX

    use strict;
    use warnings;
    
    use Mojolicious::Lite;
    
    use Validator::Custom;
    use DBIx::Custom;
    
    my $vc = Validator::Custom->new;
    my $dbi = DBIx::Custom->connect(
        data_source => "dbi:SQLite:dbname=:memory:");
    
    post '/book/register' => sub {
        my $self = shift;
        
        my $params = $self->req->body_param->to_hash;
        
        my $rule = [
            name => {message => 'Must be filled'} => [
                'not_blank'
            ],
            price => {message => 'Must be integer'} => [
                'int'
            ]
        ];
        
        my $vresult = $vc->validate($params, $rule);
        
        if ($vresult->is_ok) {
            
            eval {$dbi->insert(param => $vresult->data)};
            $self->render_json(!$@ ? {} : {error => 'db'});
        }
        else {
            if ($vresult->has_missing) {
                $self->render_json({
                    error => 'missing',
                    missing_params => $vresult->missing_params
                });
            }
            elsif ($vresult->has_invalid) {
                $self->render_json({
                    error => 'invalid',
                    messages => $vresult->messages_to_hash
                });
            }
        }
        
    } => 'book-register';
    
    app->start;
