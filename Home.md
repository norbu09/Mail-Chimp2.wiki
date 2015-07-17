Mail-Chimp2 supports the follow API calls:
# campaign handling
* campaigns_list 

# list handling
* lists_list    
* lists_members 
* lists_batch_subscribe 
* lists_subscribe 
* lists_unsubscribe 

lists_list contains the metadata and statistics about the list, i.e..

    my $response = $chimp->lists_list;
    foreach my $list (@{$response->{content}{data}}) {
       print $list->{name}, "\n";
       foreach my $stat (keys %{$list->{stats}}) {
          print "$stat = $list->{stats}{$stat}\n";
       }
    }
